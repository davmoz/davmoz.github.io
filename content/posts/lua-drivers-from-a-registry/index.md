---
title: "Device Drivers as Data: Lua Scripts Served From a Registry"
date: 2026-12-08
draft: false
tags: ["drivers", "lua", "modbus", "embedded", "energy"]
summary: "Blixt gateways no longer ship device drivers in firmware. Each device names an exact driver version, and the gateway fetches that Lua script from a registry, checks it and runs it in a sandbox. This post covers the contract a driver implements, what the host does for it, and the rules that keep the registry the only source."
math: false
---

Every Blixt gateway fetches its device drivers from one place: Sourceful's device-support registry.

A driver is the one piece of code that knows a device's register map, its sign convention and its quirks. Until this spring, adding a device meant a new firmware or container release. A colleague's March draft of the versioning spec put the problem in one line: "Lua drivers are currently baked into the gateway at build time." Today a device config says `"driver": "deye@2.7.4"`, and the gateway runs exactly that file, fetched from the registry. The registry serves 82 active drivers in production.

## Why a script and not a register map

The obvious alternative is a declarative map in TOML or YAML: address, type, scale. That covers most meters. It does not cover:

- conditional reads (read register A, and if bit 3 is set, read B as well);
- vendor handshakes, such as SunSpec model discovery;
- scale-factor registers (Fronius over SunSpec: read the scale register, then apply it to the data register);
- sign conventions that change between firmware versions.

The decision record from April puts it bluntly: a register map would need a domain-specific language (DSL) for conditionals, "which is just a worse scripting language." So a driver is a Lua file.

The gateway's control loop, `l1`, is Rust and runs on Raspberry Pi compute modules. Before the team committed to Lua, a colleague measured LuaJIT in the hot path for 30 minutes under load:

| Runtime | p50 | max |
|---|---|---|
| Native Rust (baseline) | 17.3 µs | 31.7 µs |
| LuaJIT (JIT-compiled) | 19.4 µs | 51.7 µs |

Two microseconds at the median was cheap enough. Drivers later moved off the real-time loop onto a worker thread per device, which also settled garbage collection. The first design stopped Lua's garbage collector (GC) to avoid jitter. Once drivers did their own bus reads and allocated a table per read, a stopped GC became a leak, and the kernel killed the loop process for running out of memory at about 330 MB, after roughly 80 minutes. On a worker thread, the default incremental collector is fine.

## A driver is a manifest and up to three functions

A driver defines a protocol, a manifest and up to three functions:

| Global | Required | Purpose |
|---|---|---|
| `PROTOCOL` | no (default `"modbus"`) | `"modbus"`, `"mqtt"` or `"serial"`; must match the device's transport |
| `DRIVER_MANIFEST` | no (without it: a warning, no config check) | name, version, role, config fields with types and bounds, what it emits |
| `driver_init(config)` | yes | read-only identification; `false` means "call me again in 5 s" |
| `driver_poll()` | yes | read the device, `host.emit` what was read |
| `driver_command(action, W)` | no | every write; without it the device is telemetry-only |

The manifest is read before any function runs, so a bad device config fails at start with a message that points at the field, never in the loop. A missing required field, a value below `min`, or a wrong type stops that one device; the other devices on the gateway keep running.

Everything else goes through a `host` table: `host.modbus_read`, `host.write`, `host.write_fc06`, `host.write_registers`, the decode helpers (`decode_i32_be`, `decode_f32_be`, ...), `host.emit`, `host.log`, `host.now_ms`, and the MQTT and serial groups for those transports. The sandbox removes `io`, `require`, `load`, `string.dump` and every `os` function except the clock readers. A driver cannot open a socket or a file.

Every power value follows one sign convention: positive is power into the asset (charging, grid import, load), negative is power out of it (discharge, export, PV generation). Key names carry the unit and the axis: `dc_W` on a battery, `ac_W` on a meter. A key with the wrong case is dropped by the host, so the names are the contract.

Here is part of a real registry driver, the Eastron SDM630 meter at version 1.1.3, trimmed:

```lua
PROTOCOL = "modbus"

DRIVER_MANIFEST = {
    name    = "sdm630",
    version = "1.1.3",
    role    = "meter",
    requires = {},
    options  = {},
    provides = {
        live   = { "meter.W", "meter.Hz", "meter.L1_V", -- ...
                   "meter.total_import_Wh", "meter.total_export_Wh" },
        static = { "make", "model", "sn" },
    },
}

local function f32(regs, base, off)
    if not regs then return nil end
    local idx_hi = off - base + 1            -- Lua 1-based; hi word first
    local hi = regs[idx_hi]
    local lo = regs[idx_hi + 1]
    if hi == nil or lo == nil then return nil end
    return host.decode_f32_be(hi, lo)
end

function driver_poll()
    -- One Input-Register block read.  76 regs covers 0x00..0x4B.
    local ok, regs = pcall(host.modbus_read, 0x0000, 76, "input")
    if not ok or not regs then
        -- Don't emit on a bus failure -- silent in steady-state, l1
        -- handles staleness.
        return 1000
    end

    local base = 0x0000
    local v_l1 = f32(regs, base, 0x00)
    -- ...
    local p_total = f32(regs, base, 0x34)
    local hz = f32(regs, base, 0x46)
    local import_kwh = f32(regs, base, 0x48)
    -- ...
    local import_wh = import_kwh and math.floor(import_kwh * 1000 + 0.5) or nil
    -- ...
    host.emit("meter", {
        W               = p_total,
        Hz              = hz,
        L1_V            = v_l1,
        -- ...
        total_import_Wh = import_wh,
    })

    return 1000   -- next-poll hint (ms); l1 owns the actual cadence
end
```

The whole measurement block is one FC04 request (read input registers): 76 registers instead of a dozen small reads. Every value that was not read stays `nil`, and the host sends it on as `null` (the whole stack's version of that rule is in [Null, Never Zero](/posts/null-never-zero/)). The changelog says why that matters: before 1.1.2, registers missing from a short reply were sent as zeros, and "a 0 Hz frequency would otherwise read as a deep under-frequency to the FCR droop." A frequency-response controller that sees 0 Hz reacts to a grid emergency that is not happening. (This driver predates the axis-named keys and still emits the legacy `W`, which the host reads as the meter's AC power.)

## What the host does so the driver does not have to

The split is deliberate: the driver knows the device, the host knows everything that is the same for every device.

- **Transport.** The host owns the Modbus connection. An I/O error, or three timeouts in a row, drops the link and reconnects with backoff from 100 ms to 5 s. A failed read raises a Lua error and never returns a short or padded table.
- **Staleness.** After three failed polls in a row the device's values become unknown at once. A value repeated unchanged across degraded polls is nulled from the third one, so a driver cannot replay old data by accident.
- **Limits.** The driver declares its battery's limits with `host.set_battery_limits` and writes the watts it is given. The host clamps every setpoint and reports the clamped value in the ack. During the data model rollout a driver that clamped internally made the ack report 9000 W while the battery got 5000 W. Clamping in one place fixed that.
- **Latency.** For the Fast Frequency Reserve, the ramp test of Svenska kraftnät (SvK, the Swedish grid operator) allows ±50 mHz around the activation frequency. At −0.2 Hz/s that is ±250 ms for the whole chain. A setpoint arriving 1 ms into a 100 ms poll would wait out the poll. So after each successful `host.modbus_read`, the host checks the device's work queue and, if a new setpoint is waiting, calls `driver_command` right there, before the poll continues.

That last point also answers an April question about the Zap's Lua runtime: whether a read that takes five seconds can yield to get a write out. Not mid-transaction. A Modbus request on the wire has to finish or time out. What you can do is make every read a preemption point, which needs no coroutines, only a driver that keeps its state consistent at each read.

## Two things a register map would have hidden

**The 125-register limit is the spec, not the device.** The [Modbus application protocol](https://www.modbus.org/file/secure/modbusprotocolspecification.pdf) allows 1 to 125 registers per FC03 read (read holding registers) and 1 to 123 per FC16 write (write multiple registers). The Deye driver once widened a block read from 109 to 123 registers, inside the limit. The hybrid inverter's firmware truncated the reply without an error and the trailing battery and meter registers came back as zeros, observed live as a state of charge (SoC) of 0 % and 0 W. The driver now keeps its bundles at 109 and 82 registers, and the comment above the reads records why.

**The function code belongs to the register.** On a 125 kW / 261 kWh commercial battery cabinet, three arming registers had to be written with FC06 (write single register). Written with FC16 (write multiple, count 1), they were acknowledged without a Modbus exception, read back correctly for about two seconds, and then the cabinet's controller dropped external control. Nothing on the protocol level showed the mistake. The host gained `host.write_fc06`, and it is opt-in per register, never an automatic fallback: firmware that lacks a function code may ignore it rather than refuse it, so you cannot detect the right one by trying.

The Deye fix was a new driver version and nothing else. The FC06 fix needed one new host function, once; which register takes which function code stayed in the driver.

## The registry is the only source

A driver version exists in the registry and nowhere else. The rules:

- **A version number is never reused.** A version is served from the moment it exists; there is no draft state, and replacing a version's source is refused. Until November this was a convention that nothing enforced. Since December a deleted version's number can also come back only with exactly the code it had. Package registries settled this long ago: npm says that even after an unpublish, ["that specific name and version combination can never be reused"](https://docs.npmjs.com/cli/v10/commands/npm-unpublish/), and Protocol Buffers tells you to [reserve a deleted field's number](https://protobuf.dev/best-practices/dos-donts/) because old data may still carry it. npm is stricter than we are. We allow a deleted number back with identical bytes, so an accidental delete can be undone with the same file.
- **A change starts from the registry's latest version.** Never from a local copy. In October the gateway repository still held eight driver files that had drifted from the registry, and l1 never loaded them. They were deleted. The dashboard used to read manifests from those copies first; it now reads them only from the registry and keeps each one for the process lifetime, which is safe because a version never changes.
- **The registry refuses a driver that breaks the contract.** It runs the driver on the same LuaJIT build the gateway runs and rejects syntax or library calls LuaJIT lacks (`//`, `math.type`, `string.pack`). It also runs a "no invented numbers" check: the driver is executed twice with different register values, config and clock, then through polls where every read fails and polls where every reply is short. A finite number in an emit that is the same in both runs and was not read is invented, and the driver is rejected. A `decode(...) or 0` default fails this test. Brands must be registered keys, and the DER types a driver declares (distributed energy resources, such as a battery or a PV array) must be the data model's names (`solar`, not `pv`).

A version can also carry a release signature, which the gateway checks before it loads the code; a gateway that enforces signatures loads nothing else. How that works is in [the post on signed firmware and drivers](/posts/signed-firmware-and-drivers/).

```mermaid
flowchart TD
    A["new driver version"] --> V{"LuaJIT check,<br>no invented numbers"}
    V -- "rejected" --> A
    V --> R[("registry")]
    DC["device config:<br>driver = name@version"] --> L["l1 device thread"]
    L --> K{"cached?"}
    K -- no --> F["fetch, backoff 2 s to 5 min"]
    R --> F
    F --> S["verify signature"]
    K -- yes --> S
    S --> B["sandbox load, manifest,<br>config check, driver_init"]
```

## Fetching without taking the gateway down

The gateway side had its own failure, found in October. l1 cached drivers in a directory that an environment file pointed into the container's own filesystem instead of the mounted volume. A container keeps its filesystem across restarts but not across a recreate, and the device's supervisor recreates the service on every release that changes it and on every configuration change. After a recreate the cache was empty, l1 fetched every driver at start, and one failed fetch called `exit(1)`. With `restart: always` that is a restart loop in which no device on the gateway is read or controlled. A registry outage, a network glitch or a version the registry does not serve would each have done it.

Now the cache lives on the volume. A missing driver is fetched on that device's own thread, retrying from 2 s doubling to 5 minutes. The device shows as unreachable with "driver not loaded" until it arrives; every other device runs. The fetch has a 10 s limit, follows no redirects and refuses a body over 1 MiB; the largest driver is about 60 KB.

Nothing reaches a gateway unless a device config names the version, so a new upload changes nothing in the field by itself. That is deliberate. In July 2024 a CrowdStrike content update, a configuration file rather than a code release, [crashed the Windows hosts](https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/) that received it. The [root cause analysis](https://crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf) traced it to a template with 21 input fields where the calling code supplied 20, and the fixes included a canary-first staggered rollout and letting customers choose when such updates arrive. A driver registry is the same kind of channel: content that a running system executes. Pinning per device and validating at publication are our version of those fixes.

## The ESP32 never fetched a registry driver

The same registry was meant to feed the Zap, our ESP32 gateway. That is a different budget. On a firmware branch, drivers run as Lua 5.5 bytecode built with 32-bit integers and floats, in a 24 KB arena allocated statically: allocating it at runtime split the largest free heap block, and the hole did not coalesce. A check for an over-the-air (OTA) update alone peaks at about 28 KB of heap. One open question from April was whether three drivers and an OTA download fit at the same time.

To help, the registry compiled every new driver version to stripped Lua 5.5 bytecode, a third smaller and 4 to 8 KB less of the Lua arena per poll. The branch was never merged, and no Zap ever logged a registry fetch. In December the bytecode support was removed. The registry serves source only, which is what Blixt runs.

NodeMCU, a Lua firmware for Espressif chips, attacks the same squeeze differently: its [Lua Flash Store](https://nodemcu.readthedocs.io/en/dev/lfs/) executes Lua code and its constants directly from flash, so the whole RAM heap is left for variables. The cost is that the image is built off the device, by a cross compiler, and loaded by a reflash and restart. For drivers that are supposed to change independently of firmware, that coupling is the thing we were trying to remove.

## How others ship device support

| Project | Unit of device support | How it reaches a running system |
|---|---|---|
| Home Assistant | Python integration with a [`manifest.json`](https://contributors.home-assistant.io/core/integrations/manifest/) | Core integrations ship in the [monthly release](https://www.home-assistant.io/faq/release/); custom ones are installed from repositories through [HACS](https://hacs.xyz/docs/publish/integration) |
| OpenEMS | Java OSGi bundle per device, from the ["OpenEMS Modbus Device" template](https://openems.github.io/openems.io/openems/latest/edge/implement.html) | Added to the Edge application's run requirements, or a built jar dropped into a `load` folder that Felix File Install picks up at runtime |
| evcc | YAML device templates over generic plugins | Templates are bundled with the release; user-defined devices can embed [JavaScript or Go (Yaegi)](https://docs.evcc.io/en/reference/plugins) evaluated at runtime |
| Blixt | Lua script with a manifest | Fetched by exact version from the registry |

Home Assistant core and OpenEMS give a driver a general-purpose language, the project's tests and its code review, and tie device support to a release or a deployment of the application. OpenEMS's `load` folder is the closest to what we built: a unit of device support that arrives at runtime. evcc is the strongest counterexample to the April argument: its device catalog is declarative templates, with scripting kept as an escape hatch for the devices that need it. That is a fair alternative, and for meters it would have been enough. We did not take it because our control drivers kept needing the escape hatch: Deye's write of 1 then 0 to release a latched setpoint, its wipe of six schedule slots before leaving remote mode, the battery cabinet's fixed arming order and read-back of each scale. A driver that is half template and half script has two places to look for a bug.

## What transfers

- If a driver needs conditionals, it needs a language. A declarative map ends up as a worse one.
- Make "not read" a value the whole stack carries (`nil`, then `null`), and test for invented numbers at publication, not in the field.
- Immutable, exactly pinned versions are what let every consumer cache forever and roll back by editing one string.
- A fetch that can fail must fail for one device, not for the process.
