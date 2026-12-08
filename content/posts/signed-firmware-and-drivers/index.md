---
title: "Signing Everything a Gateway Runs: Firmware for the Zap, Lua Drivers for Blixt"
date: 2026-12-08
draft: false
tags: ["security", "esp32", "ota", "firmware", "lua"]
summary: "Until December 2026 a Zap installed any image it was pointed at, and a Blixt gateway ran any Lua driver the registry served. How both now check a signature before they run new code, how a fleet already in the field moved to signed images with no way back to unsigned ones, and how driver checks went from warn to enforce."
math: false
---

Until December 2026, neither of Sourceful's two gateways checked the code it was given. The Zap, an ESP32 that reads a meter or an inverter, installed whatever firmware image an update request pointed at. The function meant to check it was a stub, and nothing called it:

```cpp
bool OTATask::verifyFirmware(const uint8_t* data, size_t len) {
    // TODO: Implement firmware verification (signature, size, version checks)
    return true;
}
```

Blixt, the gateway on battery sites, runs device drivers as Lua scripts. Its control loop, `l1`, fetched an exact `name@version` from Sourceful's driver registry, cached it for good and ran it, with no hash and no signature. So write access to the Zap's update path was code on every Zap, and write access to the registry was code on every Blixt, including the ones that deliver frequency reserves.

Both gaps closed with Zap firmware 7.0.6 and Blixt 7.18.0, released a day apart, on fleets that were already in the field.

## Two chains with the same shape

Both chains use RSA-3072 with PSS padding over SHA-256. Each has a release key that only a signing workflow can use: the workflow asks a key service to sign, the key cannot be read out of that service, and the workflow builds nothing. Each also has a development key that sits in the repository on purpose: a signature under it proves nothing, every developer's build stays one command, and production devices do not trust it.

```mermaid
flowchart LR
  subgraph Z["Zap firmware image"]
    direction TB
    Z1["Release build:<br/>no secrets"] --> Z2["Signing workflow:<br/>image digest to key service"]
    Z2 --> Z3["Check against<br/>pinned public key"]
    Z3 --> Z4["Update server"]
    Z4 --> Z5["Zap, esp_ota_end():<br/>key of running firmware"]
  end
  subgraph D["Blixt Lua driver"]
    direction TB
    D1["Upload version<br/>to registry"] --> D2["Signing workflow:<br/>name, version, sha256"]
    D2 --> D3["Registry verifies,<br/>stores, serves"]
    D3 --> D4["l1 fetches,<br/>or reads its cache"]
    D4 --> D5["l1 rebuilds statement,<br/>checks with built-in key"]
  end
  Z ~~~ D
```
*The two chains from build to device. The key service only ever sees a digest, and a device never trusts a key it is sent.*

| What is signed | Signed by | Checked by, and where | When the check fails |
|---|---|---|---|
| Zap app image | a signing workflow, over the image's SHA-256 | the Zap, in `esp_ota_end()`, before the image can become the boot image | not installed; the Zap keeps running what it runs and skips that image until its next boot |
| Zap development build | the build itself, with the repo's development key | the same | a Zap on a release refuses it |
| Lua driver version: name, version, SHA-256 of the source | a workflow started by hand for one exact SHA-256 | the registry before it stores the signature; `l1` at every load, from the registry or from its cache | registry: 400, nothing stored. `l1` in `warn`: loads and logs. In `enforce`: that device does not start, retries with backoff, every other device runs |
| Driver with only a development signature | anyone with the repo | lab gateways | production gateways treat it as unsigned |

## The Zap: the check ships inside the update

A signed Zap image is the app padded to a 64 KB boundary, followed by a 4 KB flash sector with one signature block in it: the public key and an RSA-PSS signature over the image. The block format is Espressif's ([ESP-IDF Secure Boot v2 docs](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c3/security/secure-boot-v2.html): 1,216 bytes, "a flash sector of its own").

ESP-IDF checks an image downloaded over the air (OTA) in `esp_ota_end()`, before it can be set as the boot image: the update must be signed with the key that signed the firmware the Zap is running. Every update goes through that call, whatever asked for it, so no application code decides whether an image is accepted. The OTA component only reports what the build enforces:

```cpp
if (!OtaSigning::enforced()) {
    LOG_TW(TAG, "This build installs unsigned updates");
} else if (const char* key = OtaSigning::keyDigestHex()) {
    LOG_TI(TAG, "Updates must be signed with key %s", key);
} else {
    LOG_TE(TAG, "This firmware checks update signatures but carries none: no update can be installed");
}
```

`GET /api/system` carries the same facts as `zap.otaSigned` and `zap.otaKey`, which is how a rollout is checked: every Zap on the release must report the release key's digest.

This placement is what makes the migration possible. The check is part of the app image. A Zap on 7.0.5 or older never looks at a signature sector, so it installs the first signed release like any other image, and from that release's first boot the check is in place.

What it costs, measured on the test rig (one Zap per board):

- **Flash.** At most 68 KB per image. The largest board's signed image fills 89.5 % of its 1,792 KB app slot.
- **Bandwidth.** The check runs after the last byte, so a refused image costs a full download: 10 to 15 s per refusal on the rig's LAN. A refused image is remembered by its hash until the next boot, so a bad image costs one download per boot, not a loop.
- **CPU.** An image with one byte changed was refused 189 to 217 ms after its last byte. It fails ESP-IDF's checksum before the RSA step, so that is one pass reading and hashing the 1.6 MB image. There is no separate on-chip timing of the RSA-3072 operation.
- **Heap.** The verifier allocates two 384-byte buffers and an mbedTLS RSA context. After one install and three refusals in one boot, the lowest free heap since boot was 50,912 to 70,940 B across the five boards, on a chip where [the largest free block decides what works](/posts/esp32-largest-free-block/).

## One key, and no way back

ESP-IDF compares one key with one key: the first signature block of the running firmware against the first block of the update. Everything else follows from that:

- **There is no second key.** A backup key, or a second signature on an image, is ignored.
- **The key cannot change by update.** An image signed with a new key is refused by every Zap that trusts the old one.
- **A lost release key ends OTA for the fleet.** The Zaps keep running, but nothing more can be installed over the air.
- **Development and release are separate worlds.** A bench Zap on a development build does not take a release by OTA, and a Zap on a release does not take a development build.

And there is no way back to unsigned firmware. Old releases carry no signature block, so after the first signed release no Zap can be rolled back to 7.0.5 or older by OTA. The rollback targets we had kept stopped working the morning the fleets moved; a rollback is now a new signed release.

There is one exit, tested before the point of no return. A "bridge" build has update verification compiled out and is signed with the current key. A Zap installs it because it is signed, and afterwards accepts anything, so the next image can carry a new key or none. It needs the old key, so it helps against a leaked key, not a lost one. Before the first signed release, all five rig boards went from a signed build, through a bridge build, back to the unsigned 7.0.5.

One more trap: a release build produces the app with room for a signature and none in it, because it is signed afterwards. That file must never reach a device. Firmware that checks signatures but carries none has no key to compare against, so it can never install anything again; that is the third log line above.

## Only a signing workflow can sign a release

The build that compiles a Zap release holds no secrets. A separate signing workflow builds nothing: it sends each app's 32-byte SHA-256 digest to the key service and gets a 384-byte RSA-PSS signature back. The key cannot be read out of the service, and only that workflow may ask it to sign. The signed image must then verify against the public key pinned in the repository. If no key is pinned, the pinned key is the development key, or the signature does not hold, the workflow stops and nothing is published.

The first real release run failed closed, for the wrong reason. The release environment had no `xxd`, so the helper that prints a key's digest printed nothing for the pinned key and nothing for the development key. Two empty strings compared equal, and the workflow refused: "the pinned release key is the development key". Nothing was published, but a check had passed on two failed reads. The fix makes a failed read fail:

```bash
key_digest() {
    local tmp hex; tmp="$(mktemp)"
    espsecure.py digest_sbv2_public_key --keyfile "$1" --output "$tmp" > /dev/null 2>&1 || { rm -f "$tmp"; return 1; }
    hex="$(od -An -v -tx1 "$tmp" | tr -d ' \n')"; rm -f "$tmp"
    [[ "$hex" =~ ^[0-9a-f]{64}$ ]] || return 1
    echo "$hex"
}
```

## Moving a fleet that is already in the field

The first signed release is the one moment a fleet can be lost: if it installs and then cannot take the next update, there is no way back. So the order was:

1. **7.0.6 on the rig** ([tests that run on the chip](/posts/tests-that-run-on-the-chip/)). Every board installed it, then refused the same build with one byte changed, a build signed with the development key, and an unsigned build: `esp_ota_end failed: ESP_ERR_OTA_VALIDATE_FAILED`, no restart. One board also refused the unsigned 7.0.5 when the update server pushed it.
2. **7.0.7, a version bump and nothing else, as the second hop.** All five went from 7.0.6 to 7.0.7 in about 20 s: a fleet on signed firmware can still be updated.
3. **Production.** One canary Zap on each of the two most common boards ran 7.0.7 within about 50 s and stayed stable for 10 minutes. Then all production Zaps at once: about four in five logging Zaps reported 7.0.7 within three minutes, all within five, with no OTA errors.

The download and slot-switch mechanics underneath are in [OTA on a memory-starved device](/posts/ota-on-a-memory-starved-device/).

## Blixt drivers: sign a statement, not a file

A driver release signature is over four lines of text, built by this function in `l1`:

```rust
pub fn statement(name: &str, version: &str, sha256_hex: &str) -> Option<Vec<u8>> {
    let signable = |s: &str| !s.is_empty() && !s.contains(['\n', '\r']);
    let hex = sha256_hex.len() == 64 && sha256_hex.bytes().all(|b| matches!(b, b'0'..=b'9' | b'a'..=b'f'));
    (signable(name) && signable(version) && hex)
        .then(|| format!("{STATEMENT_TYPE}\n{name}\n{version}\n{sha256_hex}\n").into_bytes())
}
```

The name and version are in the statement, so a signature cannot be moved to another driver or version number, not even one with identical code. A name with a line break is never signed: it could spell another driver's statement. `l1` rebuilds the statement from the name and version it asked for and the SHA-256 of the bytes it holds, never from the hash or version the registry sends in headers; those only carry the signature.

The public keys are compiled into `l1`, each used only if its DER encoding hashes to a pinned value. A key is never fetched, and nothing the registry sends adds one. Production gateways trust the release key only.

The registry checks every signature against keys pinned in its own image before it stores it. A version keeps its first signature, with one promotion: release may replace development, never the reverse. The route that attaches a signature needs no credentials, because a signature that verifies for exactly that driver, version and stored source is its own authorization. So the signing workflow holds no registry credential that could leak.

Release signatures come from a workflow started by hand. A person gives the driver, the version and the SHA-256 of the code they vouch for. The workflow refuses if the registry serves other code under that name and version, defaults to a dry run, and has no "sign whatever is unsigned" option. Publishing a production driver is one command: upload, then that workflow ([how drivers are served](/posts/lua-drivers-from-a-registry/)).

## off, warn, enforce

`l1` has one setting for what it does with the verdict (`verified:release`, `verified:dev`, `unsigned`, `invalid` or `untrusted`):

| Mode | Behavior |
|---|---|
| `off` | nothing is checked |
| `warn` (the shipped default) | every driver loads; one log line per driver version per start says what its signature is |
| `enforce` | only a verified driver loads |

In `enforce`, a driver without a trusted signature is handled exactly like one that cannot be fetched. The log says the driver was not loaded because of `enforce`, the device is not started, and its health says `driver not loaded` with the verdict. Its thread retries at 2 s, doubling to 5 minutes. Once the registry has served a driver that was refused, the backoff stretches to an hour, because each attempt downloads it again: 60 KB every 5 minutes is 17 MB a day on a SIM. `l1` and every other device run on. The cached file is kept, so switching back to `warn` restarts the device without the registry.

A mode value that is none of the three means `warn`, and the log says so; a typo never silently means `off`. The fetch got stricter too: no redirects, only a 200, at most 1 MiB (the largest driver is about 60 KB).

The check is one SHA-256 of the driver and one RSA-3072 public-key operation per load: 18.6 µs and 21.6 µs for a 60 KB driver in a Linux VM on Apple silicon, not yet measured on the gateway's CPU. It runs during setup for a cached driver, or on the device's own thread before the device starts, never on the real-time loop. The test that runs the real `l1` binary with signed, unsigned and altered drivers still reports `rt-alloc: 0 of 650 cycles allocated`.

## From warn to enforce

7.18.0 shipped with `warn` as the default, so nothing changed on a running gateway except new log lines. Those lines were useless for planning the switch. `warn` never asks the registry about a cached driver (a start must not wait on the network), and every cache predated signatures, so `warn` logged `UNSIGNED` for versions that were in fact signed. The check had to come from outside. The steps, over two days:

1. **Sign what production runs.** The online production gateways used six driver versions. All six were signed in one workflow run from a committed list, after a dry run. The workflow then downloads each version and judges it as a gateway would.
2. **One lab gateway in `enforce`.** Its meter driver verified and loaded. A second driver, which had no signature in that registry, logged `NOT LOADED`, and its device retried while the meter was read as before. Back in `warn`, the meter driver verified from the signature now stored beside the cache.
3. **`enforce` in production.** The setting restarts only the control loop. No cached driver had a stored signature yet, so each device asked the registry once, stored the signature and verified with the release key. `l1` was out for 2 to 19 s per gateway. The battery sites that deliver frequency reserves went last, with a go-ahead of their own.

Since that morning every Blixt gateway runs `enforce`. A gateway that was offline during the switch comes up in `enforce`, and a device whose driver version has no release signature stays down until the version is signed. That needs no access to the gateway: a later retry picks the signature up.

## How others handle this

**A signature says who released, not what is inside.** In the ASUS ShadowHammer attack, "the trojanized updaters were signed with legitimate certificates" and served from ASUS's own update servers ([Kaspersky](https://securelist.com/operation-shadowhammer/89992/)). In SolarWinds, the SUNBURST backdoor shipped in "a modified SolarWinds-signed plugin component" ([CISA AR21-039A](https://www.cisa.gov/news-events/analysis-reports/ar21-039a)), inserted by an implant that replaced a source file while the product was being built ([CrowdStrike](https://www.crowdstrike.com/en-us/blog/sunspot-malware-technical-analysis/)). Signing moves the attack to the build and the signer. Our answer is a narrow signer: the Zap's signing workflow only handles a digest, a driver signature names the exact SHA-256 a person vouched for, and each signature is a workflow run with its inputs on record. None of that stops code changed before the build; that is a review and build-integrity problem.

**Separate "what to install" from "is it genuine".** [Uptane](https://uptane.org/docs/2.1.0/standard/uptane-standard), which builds on [TUF](https://theupdateframework.io/docs/security/) for vehicles, keeps a Director repository, "mostly controlled by automated, online processes", apart from an Image repository "primarily controlled by human actors". An ECU doing full verification needs both to agree, so compromising one is not enough. Our chains have the same split in a smaller form: the update server or the device config decides which version, and a signature made outside that server decides whether the code is genuine. TUF names two attacks our designs answer directly, "wrong software installation" (name and version in the statement) and "endless data" (`l1`'s 1 MiB cap). It goes further with "a threshold/quorum of signatures" and "fast and secure key replacement and revocation"; the Zap's check reads exactly one signature block, so neither is available there.

**Keyless signing.** [Sigstore](https://docs.sigstore.dev/about/overview/) avoids long-lived keys: a certificate "bound to the provided identity", a private key "discarded after a single signing", and an append-only transparency log. Our signing workflows are close in spirit, since the key service signs only for them. We keep a long-lived key because an ESP32 checks an RSA key in a signature block, not a certificate chain and a log inclusion proof, and an `l1` that starts from its cache must verify offline.

**Warn and deny-list.** Home Assistant loads custom integrations unsigned. Its loader logs "We found a custom integration %s which has not been tested by Home Assistant", refuses one without a version key, and ships a list of known-bad versions (`BLOCKED_CUSTOM_INTEGRATIONS` in [`loader.py`](https://github.com/home-assistant/core/blob/dev/homeassistant/loader.py)). That fits a user who chose to install code on their own machine. A driver we push to a gateway that controls a battery on the grid needs an allow-list, and a signature is one.

## What transfers

- Ship the verifier inside the update: old firmware accepts the first signed release, and that release enforces from its first boot. Prove a second signed hop before the fleet follows.
- Find and test the escape hatch before the point of no return; after it, your rollback targets are dead.
- Sign a statement, not a file: name, version and hash, rebuilt by the verifier from what it asked for and what it holds.
- A warn mode that skips the enforce path cannot preview enforce. Check from outside, and make every check fail on a failed read, not compare two empty answers.
