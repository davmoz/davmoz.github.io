---
title: "The Number That Matters Is the Largest Free Block"
date: 2026-10-22
draft: false
tags: ["esp32", "embedded", "memory"]
summary: "An ESP32-C3 gateway with 70 KB free could not allocate 16 KB in one piece. How heap fragmentation showed up in the Zap, how a chaos firmware and later a hardware test bench found its causes, and why the fixes were about order and timing more than size."
math: false
---

The Zap is Sourceful's small ESP32 gateway: it reads an electricity meter or an inverter over P1, Modbus or MQTT and keeps an MQTT session over TLS to the cloud.

*Part 1 of the "Zap in the field" series. Part 2: [OTA on a device with almost no free memory](/posts/ota-on-a-memory-starved-device/). Part 3: [Tests that run on the chip](/posts/tests-that-run-on-the-chip/).*

This line, from a Zap in January 2026, is the whole post in one row:

```
D heap_monitor: Heap - Free: 70004, Min: 16672, Largest: 7680
```

70 KB free on a chip with about 266 KB of heap at boot. The biggest single allocation that could still succeed was 7.5 KB. Today's firmware will not start an MQTT TLS handshake without a 16 KB block, or create a device without 30 KB, and the heap does not get those back by waiting. Free heap said the Zap was fine. The largest free block said it was stuck.

## Free is a sum, largest is what you can get

ESP-IDF has two calls that look alike. `heap_caps_get_free_size(MALLOC_CAP_8BIT)` returns the sum of every free byte. `heap_caps_get_largest_free_block(MALLOC_CAP_8BIT)` returns the longest contiguous free run. `malloc(n)` succeeds only if one free run is at least `n` bytes long. Espressif's [heap API reference](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-reference/system/mem_alloc.html) says it in the free-size call's own notes: "because of heap fragmentation it is probably not possible to allocate a single block of memory of this size", and it points to the largest-block call instead.

The heap never compacts. There is no moving allocator and no garbage collector: a block stays where it was placed until it is freed. So a 128-byte allocation that lands in the middle of a 60 KB hole and lives for the rest of the boot splits that hole in two, permanently. The bytes are still free; the space is gone.

![Two rows of heap blocks: a healthy heap with 115 KB free and one 96 KB free region, and a fragmented heap with 70 KB free spread over ten holes of 6 to 7.5 KB, none fitting the 16 KB block a TLS handshake needs](heap-schematic.svg)
*Schematic, block positions invented. The totals in the row labels are from two real heap_monitor lines: an idle Zap in February 2026 (115,424 B free, largest 98,304 B) and the fragmented one above.*

The ESP32-C3 makes this sharper. Its default heap is two regions. `malloc` fills the RAM below `0x3FCC0000` first and only then the 116 KB of Retention RAM above it, where ordinary allocations have the lower priority. At idle the lower region is full, so the largest block lives in the upper 116 KB. Two consequences, measured later:

- Every byte moved out of IRAM or `.bss` grows the lower region and shows up almost one to one in the largest block. Moving Wi-Fi and FreeRTOS code from IRAM to flash gave 27 KB.
- Static task stacks do not help. A statically allocated 4 KB stack for the harvest worker added 4.6 KB of `.bss`, which shrank the lower region, and the idle largest block dropped from a median of 65,536 B to 59,392 B. It was reverted.

## What has to come in one piece

Most allocations on the Zap are small. These decide whether it keeps working:

| Allocation | Contiguous bytes | Where it comes from |
|---|---|---|
| TLS handshake output buffer | 4,770 | mbedTLS, every handshake |
| TLS write buffer for 4,096 B of content | 4,437 | the backend MQTT session, every write |
| TLS input buffer | record size + 365, up to 16,749 | every incoming record |
| Task stacks | 4,096 to 6,144 | harvest worker, command task, MQTT device client |
| MQTT TLS handshake gate | 16,384 | `kMqttTlsMinLargestBlock` |
| Device create guard | 30,720 | `MIN_LARGEST_BLOCK_FOR_DEVICE_CREATION` |

mbedTLS runs with dynamic buffers (`CONFIG_MBEDTLS_DYNAMIC_BUFFER`): an input buffer is allocated per record, at the record's size, and shrinks to a stub once the record is consumed. That saves memory at idle and turns every incoming record into a fresh allocation. Espressif measures the saving on its HTTPS example at 42,196 B of heap with default buffers and 22,013 B with dynamic ones ([ESP-IDF mbedTLS guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-reference/protocols/mbedtls.html)); the Zap's MQTT handshakes took 22.7 to 22.9 KB of mbedTLS memory, in line with that.

## Provoking it on purpose

In January the logs showed the largest block shrinking, but not when. That led to `fw_chaos_test`: an ESP-IDF project that linked the same components as the production firmware, opened as many sockets as production allows, connected to real devices, and then fired random events for hours. Each event was drawn by weight every 0.5 to 5 s, for 4 hours by default:

| Event | What it exercised |
|---|---|
| harvest all / harvest one | Modbus reads and the telemetry path |
| device disconnect / reconnect | the full create and destroy cycle |
| OTA check | an HTTPS request with its own TLS handshake |
| MQTT reconnect | a TLS handshake to the cloud broker |
| REST call | the local web server |
| memory pressure | allocate and free large blocks |

Every event logged free heap and largest block before and after, and the run flagged any moment the largest block fell under 50,000 B.

The first long run answered the question. An MQTT reconnect needs about 4.5 KB contiguous for its TLS buffers. After hours of mixed events the largest block was down to about 3.5 KB, and the log held 330 failed allocations, all of them `alloc(4437 bytes)` or `alloc(4770 bytes)`. Once the heap was in that state the MQTT session never came back. Espressif's [mbedTLS troubleshooting guide](https://docs.espressif.com/projects/esp-techpedia/en/latest/esp-friends/advanced-development/protocol/mbedtls-troubleshooting.html) describes the same class of failure (`MBEDTLS_ERR_SSL_ALLOC_FAILED`) and gives the remedy in the terms of this post: make sure "the maximum free block" is large enough for mbedTLS. A second finding came from the boot itself: three saved devices started at the same moment, and the largest block went from 81,920 to 49,152 B before anything else had happened.

## First round: allocate less, allocate once

The January fixes followed directly:

- **TLS settings.** Dynamic buffers, free the peer certificate after the handshake, keep no copy of it.
- **No per-request buffers.** `GET /api/devices` read every saved device config into a `malloc`'d buffer the size of the file (up to 4 KB) and freed it again, and the dashboard called it every few seconds. It became one static buffer. (In October that buffer went away again: it cost 4 KB forever and was shared between tasks.)
- **One message pool** instead of five, described below.
- **A floor on device creation.** `POST /api/devices` answers 503 when the largest block is under the guard. The guard was 50 KB in December 2025, 40 KB from January and 30 KB from March 2026.
- **A heap line every second.** Free, minimum since boot and largest block, so the logs show when the largest block moves, not only that it did.

The pool change is the pattern in miniature. Five per-type pools (PV, battery, meter, charger, log) became a single pool of 12 pre-allocated slots, each a tagged union of every message type. The biggest variant is the log message at about 550 B, so the pools went from about 20 KB to about 6.6 KB, allocated once at startup and never freed:

```cpp
template<typename T, size_t PoolSize>
DataPool<T, PoolSize>::DataPool() {
    m_dataQueue = xQueueCreate(PoolSize, sizeof(T*));
    m_freeQueue = xQueueCreate(PoolSize, sizeof(T*));
    // ...
    // Prime the free queue with all buffer pointers
    for (size_t i = 0; i < PoolSize; ++i) {
        T* p_buffer = &m_dataPool[i];
        xQueueSend(m_freeQueue, &p_buffer, 0);
    }
}
```

A producer takes a pointer from the free queue, fills the slot and sends it on; the MQTT task publishes it and gives the pointer back. When the pool is full the producer overwrites the oldest unsent message rather than allocating. Halving the pool to 6 slots brought failures not seen before, so it stayed at 12.

The chaos branch also tried staggering the boot-time device starts 2 s apart; the version that shipped came later (below). These changes helped, but they were judged by reading logs. The next round needed numbers that could be compared between builds.

## Second round: measure every transient

By September pull requests were tested on a Zap on a desk, behind a memory gate ([part 3](/posts/tests-that-run-on-the-chip/)). The fixes after that started with a reproduction on that Zap, and most ended with the same measurement before and after.

**Two handshakes at boot.** Device creates returned 503 while free heap was still 77 to 90 KB. The serial log between `largest=114688` and `largest=26624` showed the MQTT TLS handshake, a device create, and the first OTA check's HTTPS handshake running at the same time. The fix made the first OTA check wait until the first MQTT connect had settled, no device was being created, and the largest block was at least 30,720 B.

**Boot order.** With a P1 meter and three Modbus TCP devices the settled largest block was 29 KB, under the device guard. The fix was mostly about order: move code out of IRAM, run the short-lived TLS handshakes (registration, first OTA check) before the long-lived devices load, and connect devices one at a time on one stack.

![Horizontal bars: settled largest free block 29 KB before, 60 KB after moving IRAM code to flash, 66 KB with devices connecting one at a time, 72 KB with boot TLS first, 84 KB merged](boot-order-largest-block.svg)
*Settled largest free block on the test Zap in October 2026, P1 meter plus three Modbus TCP devices, median over boots, one image per step. The OTA check then required a 62 KB block; that gate is the subject of the next section.*

**Transients at runtime.** One morning the minimum free heap since boot read 1,900 B. Temporary per-task heap accounting (every block charged to the task that allocated it) gave each consumer's peak:

| Consumer | Peak |
|---|---|
| OTA check (HTTPS GET with handshake) | 28.4 KB |
| MQTT reconnect (TLS + CONNACK) | 24.8 KB |
| lwIP TCP send queues under 2 Hz dashboard polling | 56.4 KB, mostly 35 queued segments of 1,536 B |
| `GET /api/devices` handler, 8 devices | 14.7 KB for a 2,764 B body |

Any two of the big ones together reached the floor. The TCP number had a cause in our own web server code: the web server set `TCP_NODELAY` before sending, so each header write left as its own segment, and lwIP holds an MSS-sized 1,536 B buffer per segment until the peer acknowledges it. A 1,129-byte `/api/system` response left as 16 segments and held 24.6 KB.

Three changes: one gate so that only one TLS handshake runs at a time, Nagle back on for API responses, and `/api/devices` written in one pass into one buffer. The gate is an atomic holder that only a free gate can hand out:

```cpp
inline bool tlsGateTryAcquire(TlsClient client) {
    int expected = static_cast<int>(TlsClient::None);
    return tlsGateHolderRef().compare_exchange_strong(expected, static_cast<int>(client),
                                                      std::memory_order_acq_rel);
}
```

Same Zap, same load, before and after:

| Scenario | Before | After |
|---|---|---|
| `GET /api/devices` handler peak | 14.7 KB, 141 ms | 4.5 KB, 40 ms |
| 40 s of 2 Hz polling, lowest free heap | 8.3 KB | 41.5 KB |
| 2 Hz polling + forced MQTT reconnect + OTA check | 5.5 to 12.0 KB | 28.6 to 42.5 KB |

**Long-lived allocations made at the wrong time.** Free heap came back after every device was removed, but the largest block stayed at 26 KB for six hours, under the 30 KB guard, so no new device could be added until a reboot. A tracer build that hooked every allocation found the survivors. None of them were large:

- the device list grew from 8 to 16 entries on the ninth add, and its new 128 B array landed after the new device;
- the harvest worker's 4 KB stack was created on the first device enroll, above that device;
- a gateway-status reader and tracker kept 112 B and 88 B per device in vectors that grew on their first check while devices existed. That one cost 16 to 20 KB of largest block for the rest of the uptime.

The fix in each case was to allocate at boot, at the final size, before any device exists:

```cpp
GatewayStatusPublisher::GatewayStatusPublisher(DeviceManager& manager, const Chip& chip)
    : manager_(manager), chip_(chip) {
    // Capacity up front, as DeviceManager::devices: grown on a check while
    // devices existed, the arrays landed after the devices' memory, outlived
    // them and split the heap once they were removed (#448).
    reader_.reserve(DeviceManager::kReservedDevices);
    tracker_.reserve(DeviceManager::kReservedDevices);
}
```

That costs 3.2 KB of heap from boot. Before it, 4 of 6 fresh boots failed the add-and-remove cycle test; after it, 30 add-and-remove cycles each of a plain and a TLS MQTT device kept the largest block flat at 106,496 B.

Time can do what size does. A Deye control change wrote registers that simulators and some inverters ignore without an exception, so each write waited out a 5 s timeout, five in a row, up to 25 s holding the device mutex while TLS, HTTP and harvesting kept allocating around it. Runtime minimum free heap dropped from about 28.6 KB to 6.4 KB. The memory gate caught it on the next pull request, which only bumped the version ([part 3](/posts/tests-that-run-on-the-chip/)); with the writes bounded the trough came back to 22.9 KB.

## Gates that ask for what the operation needs

The OTA check used to wait for a 63,488 B largest block: the device guard plus 32 KB for a pair of 16 KB TLS buffers this image does not have. With eight devices the largest block settles near 57 KB after the first hour, so over 15.8 hours that gate was open in 0.3 % of 5 s samples, and no OTA check ran after the first hour.

The measured check never allocates more than 4,864 B at once. It needs free heap, not one large block. The gate is now derived from 95 measured checks: the check's own peak, the most the rest of the Zap took while one ran, and a margin.

```cpp
constexpr size_t kOtaCheckPeakBytes = 28404;
constexpr size_t kOtaCheckConcurrentBytes = 24800;
constexpr size_t kOtaCheckHeapMargin = 16 * 1024;
constexpr size_t kOtaCheckMinFreeHeap =
    kOtaCheckPeakBytes + kOtaCheckConcurrentBytes + kOtaCheckHeapMargin;
```

That is 69,588 B of free heap, plus a 16 KB largest block for the handshake. On the same 15.8 hours of samples the new gate is open 99.0 % of the time.

Not every measured gate won. One attempt replaced the fixed 30 KB device guard with a per-type need (a Modbus TCP device: a 22.5 KB largest block and 49 KB free; MQTT over TLS: 23.5 KB and 65 KB). On the test Zap it admitted almost no extra devices, refused some the fixed guard allowed, and did not prevent the failure that mattered: an admitted device whose setup dip starved the backend's 4,437-byte TLS write. The fixed 30 KB stayed.

## How others handle this

MicroPython's ESP32 port has tracked the same problem since 2022 in [issue #8940](https://github.com/micropython/micropython/issues/8940): Wi-Fi, Bluetooth, lwIP and mbedTLS all draw from one heap, and HTTPS requests fail with allocation errors once it is split. In one reproduction there, the largest block drops from 81,920 to 55,296 B after the first HTTPS download and stays there; with 12 KB downloads it swings down to 27,648 B, and after 29 downloads the requests fail with mbedTLS allocation errors. The maintainers' advice reads like our second round: limit concurrent sockets and TLS connections, avoid memory spikes, release large objects promptly. Their most reliable fix is one the Zap cannot use on the C3 boards: a board with PSRAM.

Safety-critical code avoids the problem by rule. Rule 3 of NASA/JPL's [Power of Ten](https://en.wikipedia.org/wiki/The_Power_of_10:_Rules_for_Developing_Safety-Critical_Code) is "do not use dynamic memory allocation after initialization". The Zap follows it where it owns the code: the message pool, the device list and the status arrays are now allocated once at boot. It cannot follow it everywhere, because Wi-Fi, lwIP and mbedTLS allocate on their own schedule inside ESP-IDF. Ordering and gating those allocations is the part of the rule that is available.

TLS has a protocol-level answer as well. [RFC 6066](https://www.rfc-editor.org/rfc/rfc6066.html#section-4) lets a client with memory limits ask for records of 512 to 4,096 bytes, but the server may ignore the request and keep 16 KB records. Our broker decides the record size, and in October a burst over 8 KB in one record dropped the session. So the Zap went the other way: it accepts the full 16 KB record and protects the heap so that the allocation for it can succeed.

## Watching it in the field

Every Zap publishes a system line with `heap_free`, `heap_largest`, `heap_min` and `uptime_s`. A dashboard over the whole fleet draws three lines across it: 69,588 B free (the OTA check), 30,720 B largest (device create) and 16,384 B largest (MQTT TLS). The question it answers is which Zaps sit under a gate, not which have little memory. In the pull-request flow the memory gate fails a run when the largest free block falls under 40 KB or the minimum free heap under 8 KB.

## What transfers

- Log and alert on the largest free block next to free heap; free heap alone hides the failure.
- Allocate long-lived memory first and at its final size; a growing vector is a long-lived allocation made at a random time.
- Serialize the big transients (one TLS handshake at a time) instead of trying to make each one smaller.
- Derive a gate from measured peaks, then measure how often it opens; a gate that never opens is a bug.
