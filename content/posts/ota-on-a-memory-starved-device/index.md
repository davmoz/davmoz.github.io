---
title: "OTA on a Device With Almost No Free Memory"
date: 2026-10-25
draft: false
tags: ["esp32", "ota", "embedded"]
summary: "Updating an ESP32-C3 gateway that has 70–100 KB of free heap and a weak Wi-Fi link: a first-boot crash, a check that never ran, ESP32-S3 Zaps that never updated, and a resume path that wrote the wrong bytes into the image. What failed, why, and what the update path looks like now."
math: false
---

An update on the Zap is the most memory-hungry thing it does. Checking for one is an HTTPS request that peaks at 28.4 KB of heap, handshake included. Downloading one needs an HTTP client with its buffers and CA roots, about 9 KB for as long as the download runs, while the Zap keeps reading its meters and publishing over its own MQTT-over-TLS session. All of that on an ESP32-C3 that typically has 70 to 100 KB free, often over Wi-Fi at the edge of its range.

*Part 2 of the "Zap in the field" series. Part 1: [The number that matters is the largest free block](/posts/esp32-largest-free-block/). Part 3: [Tests that run on the chip](/posts/tests-that-run-on-the-chip/).*

In 14 days in October, production showed about 580 OTA starts on 150 Zaps. All 8 downloads that failed for good came from one Zap with a weak link. Getting there took most of a year of failures, each of which first looked like something else.

## An update downloads at boot, into the slot not running

Every Zap asks the update server which build it should run, every 2 minutes with ±20 % jitter so the Zaps do not all ask at the same second.

```mermaid
flowchart TD
  A([Boot]) --> B{"Gate: MQTT settled,<br/>no device create,<br/>69,588 B free, 16 KB block"}
  B -- "held 20 min" --> R["Restart, check at boot<br/>(at most every 6 h)"]
  B -- open --> C["Ask the update server<br/>which build to run"]
  C --> D{"Version differs?<br/>not 0.x, not blocked"}
  D -- no --> W["Wait 2 min ± 20 %"]
  W --> B
  D -- "yes, later in the boot" --> R
  D -- "yes, first check of the boot" --> E["Download: first 24 bytes<br/>name the chip"]
  E -- "link drops" --> F["Resume from the byte after the cut:<br/>new client, read only a 206"]
  F --> E
  E --> G{"Image complete:<br/>validate + signature"}
  G -- refused --> X["Skip this image<br/>until next boot"]
  G -- ok --> H(["Switch app slot, restart"])
```

Two design rules shape the diagram. A Zap downloads only from the first check of a boot, before its saved devices load, because that is when the heap is cleanest; an update found later restarts the Zap and lets the boot check fetch it. And the Zap has two 1,792 KB app slots: it writes the new image into the slot it is not running, and only a complete, valid image switches the boot slot.

## A crash that needed BLE, Wi-Fi setup and an OTA check, in that order

In January a factory-new Zap crashed on its very first boot, every time, right after the user configured Wi-Fi over Bluetooth. A Zap that already had Wi-Fi saved booted fine. Disabling the OTA check made the crash go away, which pointed at the wrong place: the OTA check was only the first large TLS allocation after Bluetooth had been shut down.

The Bluetooth teardown killed its own message pump task with `vTaskDelete` while the pump could still be working, and called `nimble_port_deinit()` before the NimBLE host task had finished exiting. The fix's own comments name the result: heap corruption. The next big allocation found it.

The first fix stopped the crash by not deinitializing NimBLE at all. The Zap stopped crashing and kept the Bluetooth stack's memory for the whole boot, which cost far more largest block than the device could spare. The fix that stayed tears Bluetooth down in order:

```cpp
// Set shutdown flag FIRST to prevent new requests from being enqueued
// NOTE: isActive() returns true while _shuttingDown is true, preventing
// OTA/MQTT from starting until shutdown is fully complete
_shuttingDown = true;
// ...
if (xSemaphoreTake(s_host_task_done, pdMS_TO_TICKS(2000)) == pdTRUE) {
    // IMPORTANT: Add delay to let nimble_port_freertos_deinit() complete.
    // The semaphore is given BEFORE vTaskDelete(NULL) is called, so we need
    // to wait for the task deletion to fully complete before calling
    // nimble_port_deinit(), otherwise we get heap corruption.
    vTaskDelay(pdMS_TO_TICKS(50));
    // ...
    hostTaskExited = true;
}
```

The pump gets a NULL pointer through its queue and exits by itself, and while any of this is in progress, Bluetooth counts as active, so neither OTA nor MQTT may start.

## OTA must not wait for MQTT

The order of OTA and MQTT at boot flipped three times. In December, MQTT waited for the first OTA check, so the check's TLS buffers would be allocated on a clean heap. In January that flipped: the phone app learns the Zap's firmware version over MQTT and shows an "installing new firmware" screen, so MQTT had to connect first, and the OTA check waited until MQTT was connected.

That dependency stranded Zaps. A Zap whose MQTT session could not come up, after a TLS or certificate change for example, could never check for the update that would have fixed it. In March the condition went back to Wi-Fi up and Bluetooth off, and nothing about MQTT. Today the first check waits for the first MQTT attempt to end, connected or failed, so the two TLS handshakes never overlap; it never waits for MQTT to succeed.

## A check that never ran

In early October the OTA check ran only when the largest free block was at least 63,488 B. On a Zap with eight devices that gate was open in 0.3 % of samples over 15.8 hours, and no check ran after the first hour. The Zaps with the most devices, the ones most likely to need a fix, were the ones that never heard of one. The check needs free heap, not one large block, so the gate became 69,588 B free and a 16 KB block, open 99.0 % of the time on the same samples ([part 1](/posts/esp32-largest-free-block/) has the measurements).

That still leaves Zaps whose heap never covers the check, typically several MQTT devices over TLS at about 21 KB each. For them the check now has a deadline:

```cpp
constexpr uint32_t kOtaCheckDeferRestartMs = 20U * 60U * 1000U;
constexpr uint64_t kOtaCheckRestartMinUptimeMs = 6ULL * 60ULL * 60ULL * 1000ULL;

inline bool otaCheckRestartDue(uint32_t gateDeferredForMs, uint64_t uptimeMs, bool bootWasForCheck) {
    if (gateDeferredForMs < kOtaCheckDeferRestartMs) {
        return false;
    }
    return !bootWasForCheck || uptimeMs >= kOtaCheckRestartMinUptimeMs;
}
```

A check the gate has held for 20 minutes restarts the Zap, and the check runs at boot before the devices load. A marker in RTC memory that survives the software reset tells the next boot why it started, so a Zap that is always short restarts at most about four times a day, not every 20 minutes. If the boot check finds an update, the saved devices wait up to 5 minutes for the download.

## ESP32-S3 Zaps that never updated

Some Zap models run on an ESP32-S3. In October it turned out that none of them took updates over the air. Every check logged the same thing:

```
ota_checker: HTTP GET successful, code: 200
ota_checker: Firmware is for esp32c3, device is esp32s3 - skipping
```

The Zap read a `chip` field from the server's answer and assumed `esp32c3` when the field was missing. The server had never sent one. One S3 Zap in production had run the same old version for 33 days while a newer S3 build waited for it.

The fix reads the image header. An ESP-IDF app image starts with the magic byte `0xE9`, and bytes 12–13 hold the chip id, little endian: 5 for the ESP32-C3, 9 for the ESP32-S3. The server's answer now carries the chip from that header, and the Zap no longer trusts the field alone: it reads the first 24 bytes of the download before it suspends anything or writes a byte, and refuses an image for another chip or a download that is not an image at all. A refused image, identified by its hash, is not tried again until the next boot. Before that rule, an image that failed validation restarted the Zap for a clean update every few minutes. ESP-IDF's own image validation compares the chip id too ([OTA API](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-reference/system/ota.html)); reading it from the first 24 bytes refuses the image before any of it is written.

The check is narrower than it looks. The chip id says which chip, not which board, and the Zap's ESP32-C3 boards all carry id 5. What keeps a HAN Zap off a P1 image is the build the server assigns it, not the header. The public example of getting that wrong is LockState in 2017: firmware meant for one lock model went to another, about 500 locks could not reconnect to receive a fix, and owners mailed them back for a manual update ([The Register](https://www.theregister.com/2017/08/11/lockstate_bricks_smart_locks_with_dumb_firmware_upgrade/)).

## The resume path, written once and wrong twice

On a weak link a 1.5 MB download breaks. In January the download got a resume: when a read fails, reopen with `Range: bytes=<written>-` and continue, five tries. The HTTP clients were also reused rather than created per request, out of fear that creating and freeing them every few minutes would fragment the heap, so the download kept one shared client. That code held two bugs that took until October to surface.

**The header outlived the download.** The shared client kept its `Range` header after a download gave up, so the next attempt on the same boot asked for the tail of the image. A production Zap logged it exactly:

```
15:28:50 E ota_task: Max retries reached after 116293/1551872 bytes
15:28:55 I event_publisher: Publishing event: ota/ota_started
15:29:00 I ota_task: Firmware size: 1435579 bytes
15:29:06 E ota_task: Error: esp_ota_write failed: ESP_ERR_OTA_VALIDATE_FAILED
```

1,435,579 is 1,551,872 minus 116,293. The same Zap did it again that day and two days later, until a reboot gave it a fresh client. The client also kept its buffers and a heap copy of the CA roots after any failed download: about 9.6 KB, held until the next restart. Sharing the client to spare the heap had left 9.6 KB stranded on it. Now every download creates its own client and frees it on every return path. A heap trace of a failed download on the test Zap: 9.6 KB of OTA survivors before, none after.

**A refused resume's body went into the image.** When a resume got an answer other than `206 Partial Content`, the code closed the client and tried again. But `esp_http_client_fetch_headers()` caches the body bytes that arrive with the headers, and the next `esp_http_client_read()` hands them out even after `esp_http_client_close()`. So a proxy's 503 page was written into the firmware partition as image data, 492 bytes per round. Each body also counted as progress and reset the retry counter, so the attempt never gave up:

```
E ota_task: Server returned 503 instead of 206 Partial Content
W ota_task: Read failed at 214760/1559824 bytes, retry 1/5 with Range header
E ota_task: Server returned 503 instead of 206 Partial Content
W ota_task: Read failed at 215252/1559824 bytes, retry 1/5 with Range header
```

No production Zap had hit it; their failed resumes got no answer at all. HTTP allows both answers: "A server MAY ignore the Range header field" ([RFC 9110, section 14.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.2)), and then it sends a 200 with the whole file. A resuming client has to check the status before it trusts a single byte of the body. The fix gives each resume attempt a new client, reads the stream only after a 206, and frees the old client before it waits:

```cpp
static constexpr uint32_t kResumeDelaysMs[] = {1000, 15000, 30000, 60000, 60000};

static bool resumeAt(esp_http_client_handle_t& client, const char* url, const char* caCerts,
                     size_t offset, int& attempts) {
    while (attempts < kMaxResumeAttempts) {
        // The old client's buffers are freed for the wait.
        esp_http_client_cleanup(client);
        client = nullptr;
        // ... wait kResumeDelaysMs[attempts], new client, Range: bytes=<offset>-
        const int remaining = esp_http_client_fetch_headers(client);
        const int status_code = esp_http_client_get_status_code(client);
        if (status_code == 206) {
            // ...
            return true;
        }
        LOG_TE(TAG, "Server returned %d instead of 206 Partial Content", status_code);
    }
    return false;
}
```

The delays are deliberate. The old code waited out a 60 s read timeout by accident after every failed resume, and that accident is what let weak-link Zaps finish. Shrinking it to the old 1 s pause would have made the code cleaner and the fleet worse, so the wait stayed, now explicit.

ESP-IDF's `esp_https_ota` can now resume a failed download itself, from the number of bytes already written, using HTTP range requests ([ESP HTTPS OTA](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/api-reference/system/esp_https_ota.html)). The Zap's download is its own code, written around the TLS gate and the header check, and the built-in path has not been measured against it on a weak link.

## Any version difference installs, older ones too

A Zap installs the build the server names whenever MAJOR.MINOR.PATCH differs from its own, older as well as newer, so serving an older build rolls Zaps back. For seven weeks in the autumn it installed only newer versions, and a Zap on 7.0.0 could not be rolled back over the air at all. Two exceptions are hard-coded: a 0.x version is a development build and is never installed from the server, and one version that bricked Zaps has been refused by number since February.

"Any difference" creates a loop risk: an image that runs as another version than the server names (a mislabeled upload, or a tag that does not match `version.h`) would be installed after every restart. So each install from the server is recorded in NVS, the flash key-value store that survives updates: the server's hash for the image, the version it named, and the new image's ELF SHA-256. When the server offers that hash again and the Zap is running that exact image, it logs one warning per boot and does not install it. On the test Zap, a 7.0.0 image uploaded as 6.9.8 installed once, then logged `Fleet firmware 6.9.8 is the image this Zap installed, and it runs as 7.0.0 - not installing it again`. A release now fails if its tag does not match `version.h`.

Since version 7.0.6 every image is also signed: the Zap checks the signature in the last validation step before it switches slots, and does not try an image it cannot verify again until the next boot. [Signed firmware and drivers](/posts/signed-firmware-and-drivers/) covers the design.

## No clock, no TLS

TLS checks certificate dates, and the MQTT login carries an expiry, so the Zap needs the real time before either. The clock came only from SNTP, and SNTP started only on one success path of the Wi-Fi connect. An IP address that arrived after that function stopped waiting, or a network that blocks UDP port 123, left the Zap with no clock: no MQTT, no OTA check, no restart, unreachable even by an update.

Now SNTP starts on every IP event, and when a link has been up for 30 s without a valid clock, the Zap asks its backend for the time, backing off from 30 s to 10 minutes between tries. On the test Zap, with NTP made unreachable in a diagnostic build, the clock was set at 39.1 s and MQTT connected at 40.4 s. The previous release never started MQTT in that network.

## Proving an update on hardware

`tools/hil/ota_e2e.py` runs one complete OTA hop on a real Zap from an image server on a development machine. It loads the Zap's devices, waits until they harvest, samples the heap, serves the image with Range support and requests the update. After the restart it checks that the whole image was served, that the serial log shows the new version on the other app slot and exactly one boot, that the boot's OTA check was answered, that MQTT is up and every device harvests with its saved settings, and that the heap holds its floors.

Two switches reproduce the October bugs: `--interrupt-at BYTES` cuts the first download and drops every resume, and `--resume-errors N` answers the first N resumes with a 503 page before a 206. Every resume must ask for the byte after the cut. On the old code the resumes asked for 300000, then 300492, 300984 and 301476, one 503 body further each time. On the fixed code all four asked for 300000.

The last check reads the build from the Zap itself. `GET /api/system` reports `firmwareBuild`, the `git describe` of the running image. The serial boot banner is no proof: the logger reopens the port about half a second after a reset, and the banner prints before that.

## What transfers

- A device that cannot reach its update server cannot be fixed; keep the update path independent of every other subsystem, including the one most likely to break.
- Resume a download with a fresh client per attempt, and read a body only after the status you asked for.
- A heap gate that holds an update must also have a deadline; check how often it actually opens.
- Decide compatibility from the artifact itself (the image header), not from metadata that someone has to remember to send.
