---
title: "Hard Real-Time on a Raspberry Pi: What Kept Our 20 ms Loop on Time"
date: 2026-10-12
draft: false
tags: ["real-time", "rust", "linux", "embedded", "energy"]
summary: "Blixt's battery control loop runs every 20 ms at SCHED_FIFO on one core of a Raspberry Pi compute module. One day of measurements on a Pi 4B found no problem a PREEMPT_RT kernel would fix. The real work came later: keeping our own threads, file I/O and memory away from that core."
math: false
---

`l1` is the control loop in Blixt, Sourceful's battery gateway: one Rust binary that wakes every 20 ms and decides what each battery and inverter on a site should do.

The hardware is a Raspberry Pi-class compute module (CM4, CM5, or EDATEC's 512 MB ED-CM0) inside an EDATEC industrial PC. The same box also runs a web dashboard, a cloud uplink, a Modbus proxy, a 4G modem and Wi-Fi. The deadline that matters most comes from the Fast Frequency Reserve of Svenska kraftnät (SvK), the Swedish grid operator: at the strictest tier a battery must reach full power within **0.70 s** of the frequency crossing 49.5 Hz. A cloud round trip, 50 to 150 ms when the link is up and unbounded when it is not, cannot sit in that path, so frequency, droop curve and setpoint all live in `l1`, on the gateway. (How we prove the battery meets the requirement is in [the SvK test post](/posts/testing-batteries-against-svenska-kraftnat/).)

Keeping that loop deterministic took one day of measurement in April, then six months of finding the ways our own code got in the way.

## Measure the knobs before buying a kernel

The original design spec asked for a PREEMPT_RT kernel, Linux with the real-time (RT) patch set that makes nearly all kernel code preemptible. A colleague started the repo in April from an earlier experiment, and its decision memo argued that maintaining one is not free: the RT patch lags mainline, it needs a build pipeline, and kernel security updates become our job. So the repo's first commit, on 2026-04-16, was not a controller. It was `jitter_bench.c`, a plain C loop: `mlockall`, pre-allocated sample buffers, `clock_nanosleep` on an absolute deadline. It measures how late each wake-up is.

One Pi 4B for every row, stock Raspberry Pi OS `6.12` kernel (not PREEMPT_RT), `performance` governor, 60 000 wake-ups at 1 ms per row:

![Wake-up latency on a Pi 4B: SCHED_FIFO cuts the tail from milliseconds to tens of microseconds; isolcpus, IRQ steering and network load move it a little](wake-latency.svg)
*p99.9 and maximum wake-up latency per configuration, log scale. Measured on a Pi 4B in April 2026; source: the decision memo in the Blixt repo. A ninth row, iperf3 with a second IRQ setting (maximum 29.3 µs), is left out because the memo labels its IRQ setting inconsistently.*

The scheduler class is the only setting that changes the order of magnitude. Under the same CPU stress, the default time-sharing class SCHED_OTHER has a p99.9 of 2 982 µs and the fixed-priority real-time class SCHED_FIFO, at priority 80, has 11.4 µs, a factor of 261. `isolcpus=3`, a boot option that keeps ordinary tasks off CPU 3, brings the quiet maximum from 49.5 to 13.8 µs. Moving the NIC interrupts to CPUs 0 to 2 by hand changed nothing: on the Pi 4B's GIC-400 interrupt controller the kernel already routes an interrupt to the lowest CPU in its mask, and with `isolcpus` that is never the isolated core.

Under load every row with FIFO, a pin and isolation lands at a maximum of 23 to 29 µs, whether the load is CPU stress or 93 Mbit/s of `iperf3`. Two unrelated loads giving the same tail looks like a hardware floor (cache misses, DRAM refresh), not a kernel preemption path, and shortening the preemption path is what PREEMPT_RT does. Against a 700 ms budget, 29 µs is 0.004 %. We never ran a PREEMPT_RT kernel on the board, so this is an inference, and the decision memo says which rows to rerun to falsify it. We kept the stock kernel and wrote down what would reopen the decision: a use case that needs under 10 µs, a long run that shows thermal spikes, or new silicon such as the CM5's Cortex-A76.

Two longer runs came after. LuaJIT drivers, then called inside the RT cycle, ran 30 minutes at 20 ms under stress with a 51.7 µs maximum and no garbage-collector spikes. The full stack (Modbus meter thread, droop curve, IPC to the layer above) ran 90 000 cycles over 30 minutes with p99 28.8 µs and a maximum of 113.2 µs, about 0.6 % of the 20 ms cycle.

### The field starts from PREEMPT_RT, and two of our points need qualifying

Most real-time Linux guidance starts from a real-time kernel. ROS 2's design notes say that ["neither deterministic user code on a non-real-time operating system or nondeterministic code on a real-time operating system will result in real-time performance"](https://design.ros2.org/articles/realtime_background.html), and name the RT_PREEMPT patch as one such system. Two of our points need correcting or qualifying against that:

- **The maintenance argument was already out of date.** PREEMPT_RT has been [in mainline since Linux 6.12](https://kernelnewbies.org/Linux_6.12), released in November 2024, with [arm64 among the first three architectures](https://lwn.net/Articles/989212/). The kernel we measured on was a 6.12. In mainline it is now a config option, `CONFIG_PREEMPT_RT`, not a patch to track. Our real cost is narrower: the gateways run balenaOS, whose kernel ships with the OS image, so turning the option on means building and maintaining our own image. The decision rests on the measurements, not on the patch argument.
- **Our runs were short.** OSADL, which tracks real-time Linux latency across many boards, takes the worst case from [two runs of five and a half hours every day](https://osadl.org/?id=962) and keeps the record for years. Our longest run was 30 minutes. A rare spike that shows up once in hours would not be in our data. Against a 700 ms deadline a millisecond spike would still not matter, but we have not shown that the tail stops there.

## One RT thread, and everything slow somewhere else

The loop itself is the textbook shape: an absolute deadline, a sleep until it, the work, a watchdog pet.

```rust
for i in 0..iterations {
    let deadline_ns = start_ns + period_ns * (i as i64 + 1);
    rt::sleep_until_monotonic_ns(deadline_ns)
        .map_err(|e| format!("clock_nanosleep: {}", e))?;
    // ...
    let wake_ns = rt::now_monotonic_ns();
    // ... drain commands, decide per device, site limits, hand intents to workers
    if let Some(ref mut wd) = watchdog {
        let _ = wd.write_all(b"V");
    }
    // ...
}
```

Everything slow runs somewhere else. On the gateways the loop is the only thread at SCHED_FIFO 80, pinned to CPU 3. Every other thread in the process runs SCHED_OTHER on CPUs 0 to 2:

```mermaid
flowchart LR
    subgraph RTCPU["CPU 3, SCHED_FIFO 80"]
        RT["RT loop<br>20 ms, no I/O, no alloc"]
    end
    subgraph OTHER["CPUs 0-2, SCHED_OTHER"]
        CI["control-in<br>ZMQ commands"]
        SW["state-watch<br>reads control files"]
        WR["state-writer<br>writes files"]
        DW["device workers<br>Lua driver, Modbus, MQTT"]
        FP["frame publisher<br>builds frames"]
    end
    CI -->|"command queue, override slots"| RT
    SW -->|"atomic, bounded queue"| RT
    RT -->|"try_submit"| WR
    RT -->|"intent, work queue"| DW
    DW -->|"state snapshot"| RT
    RT -->|"latest-wins slot"| FP
```

Each device has its own worker thread that runs its Lua driver and talks to the device. The loop never runs Lua and does no file or bus I/O; each cycle its only writes are the watchdog byte and one fixed-size datagram to a local, non-blocking audit socket. It reads the newest state each worker left, decides, and leaves an intent. Every arrow in the diagram crosses through memory: an atomic, a slot read with `try_lock` that keeps last cycle's value when contended, or a short lock around a copy or a drain.

That is the design. The next sections are where the code did not match it.

## Our own threads were sitting on the RT core

In October, `/proc/<pid>/task/*/stat` on a lab gateway (a CM5) showed 22 of l1's 25 threads at SCHED_FIFO 80, all on CPU 3 (#356). Device workers, MQTT clients, the control receiver, the state writer and two of libzmq's threads were all there.

The cause was ordering. `main` pinned itself and raised itself to FIFO during setup, before it spawned anything, and on Linux a new thread inherits its creator's policy, priority and CPU affinity ([`sched(7)`](https://man7.org/linux/man-pages/man7/sched.7.html): "Child processes inherit the scheduling policy and parameters across a fork"). Every thread doing blocking Modbus or Lua work was runnable at the loop's own priority on the loop's own core. A SCHED_FIFO thread runs until it blocks, is preempted by a higher-priority thread, or yields, so the loop waited until that thread blocked or yielded. The behavior had been there since the first version of `rt.rs`.

The fix (#358) reverses the order. `main` drops itself to SCHED_OTHER on the non-RT CPUs first, spawns everything, including libzmq's I/O threads, which a per-call-site wrapper would have missed, and raises only itself, right before the loop:

```rust
/// `SCHED_RESET_ON_FORK`: a thread this one creates later starts at
/// SCHED_OTHER, never at the RT priority (#356).
pub fn set_fifo_priority(prio: i32) -> io::Result<()> {
    let param = libc::sched_param { sched_priority: prio };
    let rc = unsafe {
        libc::sched_setscheduler(0, libc::SCHED_FIFO | libc::SCHED_RESET_ON_FORK, &param)
    };
    // ...
}
```

`SCHED_RESET_ON_FORK` covers a thread the loop might still spawn later. A new `rt-check` thread reads `/proc/self/task` 10 s after start and every 10 minutes, and logs `rt-check: 26 threads, 1 FIFO (expected 1), 0 non-RT allowed on the RT CPU`.

One lazy spawn was left: `state-writer` started on first use, which could be inside an RT cycle. #360 starts it during setup instead.

Measured on the CM5 over two 12-minute windows with the same six devices, from the loop thread's own `schedstat`:

| Loop thread | Before | After |
|---|---|---|
| FIFO threads in the process | 22, all on CPU 3 | 1, the loop |
| Run-queue wait, total | 42.5 ms | 0.7 ms |
| Run-queue wait per wake-up | 1.2 µs | 0.02 µs |
| CPU time | 0.38 % | 0.38 % |

The averages were small because the other threads mostly sleep on I/O. The risk was the worst case: a driver that stays busy on the CPU at the loop's own priority.

## A file lookup is I/O

On 2026-10-01 a battery site on the SvK market started losing every device in our cloud for 10 to 14 s, 20 to 60 times a day. The cause was on its eMMC: the Modbus proxy rewrote a 14 MB JSON traffic log every second, about 7 MB/s of writes and 59 % iowait (#310). Kernel stacks showed l1's device workers in D-state (uninterruptible sleep) in `mkdirat` and `renameat`, waiting on writeback. They wrote a snapshot file inside every telemetry read, about 7 times a second per device.

The RT loop was not among the stalled threads, but it touched files too: it wrote a status file about once a second, opened `freq_override.txt` every 20 ms and read four control files every 500 ms. The reads write nothing to disk, but each is a path lookup in the same directory where a rename can hold the directory lock while it waits for writeback. One bad second and the loop can wait behind it.

Four changes removed file access from the loop and the device workers:

- **#314:** one `state-writer` thread for the process. `submit(path, bytes)` puts the bytes in a latest-wins slot per path. The RT loop uses `try_submit`, which never waits. Every 200 ms the writer writes each pending file once, atomically with a temp file and a rename.
- **#324:** test frequency and droop overrides arrive as ZeroMQ (ZMQ) messages and land in memory. The loop reads them through a `Reader` that uses `try_lock`, clones only when a revision counter moved, and drops a value 3 s after its last re-send.
- **#327:** a `state-watch` thread reads the four control files. It hands the mode to the loop as an atomic and one-shot commands through a bounded queue the loop drains with `try_lock`.
- **#315:** the same fix in bridge-host, the cloud uplink. It ran on a single-threaded tokio runtime and called `fsync` from it, so one slow disk call froze every task. That is why the cloud gap (11.2 s) was longer than l1's own stall (6.6 s).

The files are still the persisted state, read once at startup. After that a blocked read stalls only the watcher, and the loop keeps the last values.

## No allocation, and no locked memory nobody uses

`mlockall(MCL_CURRENT | MCL_FUTURE)` is standard RT practice: no page faults in the hot path. `MCL_FUTURE` also locks ["new pages required by a growing heap and stack"](https://man7.org/linux/man-pages/man2/mlock.2.html). The cost is that every byte the process reserves is resident and locked, whether it is used or not.

On a 512 MB board that mattered. One gateway ran out of memory with swap full, l1 the largest process at about 113 MB. The container engine stopped answering and a watchdog restarted the engine. The services set to `unless-stopped` stayed down for six days (#355). Measuring showed a fixed footprint, not a leak (#371):

| Locked by `mlockall` | Before | After |
|---|---|---|
| Telemetry CSV buffer, 1 M records × 88 B | 86 072 kB | 0 in a run that never ends |
| libzmq thread stacks, glibc's default 8 MiB | 4 × 8 192 kB | 2 × 256 kB |
| Locked total (7 devices, soak test) | 135 387 kB | 16 435 kB |

The buffer only feeds a CSV written when a bounded bench run returns, and a production run never returns. Linux also offers `MCL_ONFAULT`, which locks a page only once it is touched and would have hidden both items. We did not use it: it moves the page fault to the first touch, which can be inside an RT cycle. The thread stacks came from `RLIMIT_STACK`; `pthread_setattr_default_np` now gives every thread created with default attributes 256 KiB. With l1 at about 12 MB plus 1.4 MB per device, the container got `mem_limit: 64m`, so a future leak kills l1 alone and `restart: always` brings it back.

The loop also allocated every cycle, which never grew memory but put `malloc`, its arena locks and possible page faults on the RT thread. Debug builds now count the RT thread's allocations per cycle and per section (#385). The first run printed:

```
rt-alloc: 1950 of 1950 cycles allocated after warm-up (12438 allocations; ... decide=9750 ...)
```

Five `Vec`s in the decide step, a `format!`ed topic and a JSON body per device per cycle, and more. The vectors are now sized once and cleared, and the frames are built by a separate publisher thread from plain values the loop leaves in a slot. An integration test runs the debug binary with control traffic and fails unless it prints `rt-alloc: 0 of`.

The counter could not see one allocation: it happened under a lock the loop takes, but on another thread. The work queue reserves 32 slots so the loop's pushes never grow it. Its starvation drain took the heap with `std::mem::take`, which leaves a heap with capacity 0, so the next push under that lock allocated and the reserved slots were gone for good. The fix takes the item out of the heap's own buffer, and `BinaryHeap::from` rebuilds the heap in that same buffer (#399):

```rust
let mut v = std::mem::take(q).into_vec();
let Reverse(read) = v.swap_remove(at);
*q = BinaryHeap::from(v);
```

A second audit now counts allocations made while that lock is held, on any thread. Before the fix: 32 allocations in 32 drains. After: 0.

## Commands first, but telemetry must not starve

Each device worker pops a priority queue: emergency, command, sequence (init and deinit), maintenance (the inverter's remote-mode keepalive), telemetry. Setpoint writes coalesce, so when the setpoint changes every cycle only the newest reaches the bus. Command latency no longer waits for the poll interval.

Strict priority had a failure mode we found during an SvK sine test in June (#74). A continuously changing setpoint keeps a write pending at all times, commands outrank telemetry, and the driver's poll never ran. The inverter followed fine, but the snapshot froze, and the test runner scored frozen data. A queued read older than 100 ms now goes before commands, never before an emergency. Command freezes went from 5 s to 0.5 s, measured-power freezes from 9.8 s to 1.0 s, and the scored gain from 1.27 to 1.0006.

Two smaller rules came from the same queue. A device's `poll_interval_ms` must be at least 10 ms, or the device does not start (#343). And a fixed 150 ms "slow cycle" threshold made two bus-limited inverter simulators log 3 047 lines in 15 minutes; a cycle is now slow above twice the device's own cadence, logged once at onset and then as one summary a minute (#353).

## The watchdog is the last line

l1 writes `V` to `/dev/watchdog` every cycle. If the loop wedges, the board reboots instead of holding the last setpoint. Two code paths slept on the RT thread on purpose: before a restart and at shutdown, the loop waits for each device to land a final 0 W write, for the largest poll interval plus 0.5 s (restart) or plus 2 s (shutdown, which also waits for the driver's deinit). Those sleeps did not pet the watchdog, so a large poll interval and a short watchdog timeout could reboot the gateway in the middle of a clean shutdown. `sleep_petting_watchdog` now pets about once a second across the sleep (#442). A gateway without `/dev/watchdog` logs a `WARNING` at start instead of a quiet line, because then nothing recovers a wedged loop.

## What transfers

- Measure the knobs before you adopt a kernel: on this hardware the scheduler class was worth a factor of 261, and PREEMPT_RT had no measured problem to fix.
- Threads inherit policy and affinity. Drop to non-RT before spawning anything, raise the RT thread last, and check `/proc` at runtime.
- A path lookup is I/O. Connect the RT thread to the rest of the process only through atomics, `try_lock` slots and pre-sized buffers.
- `mlockall` locks what you reserve, not what you use. Count locked memory as well as allocations.
