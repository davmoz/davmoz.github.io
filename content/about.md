---
title: "About"
date: 2026-12-08
draft: false
summary: "What this blog covers: firmware, gateways and device drivers at Sourceful."
ShowReadingTime: false
ShowBreadCrumbs: false
ShowPostNavLinks: false
ShowToc: false
menu:
  main:
    weight: 30
---

This blog covers the parts of [Sourceful](https://sourceful.energy)'s energy platform that sit between a battery, an inverter or a meter and the cloud: firmware, gateways, and the drivers that talk to devices. In 2026 that work came to 996 pull requests across 37 Sourceful repositories, most of them in the Zap firmware and the Blixt gateway. The posts write down what it taught, with the numbers.

## Zap firmware

The **Zap** is an ESP32-C3/S3 device that reads a smart meter (P1/HAN) or an inverter (Modbus TCP/RTU, MQTT) and sends the data to the cloud. Its firmware is C++ on ESP-IDF: device profiles, the local REST API, BLE onboarding, Wi-Fi/Ethernet, MQTT over TLS, OTA. Most of the hard problems are about memory: a device with a few hundred kilobytes of RAM that must keep a TLS session to the cloud open without fragmenting its heap.

## Blixt gateway

**Blixt** is the bigger gateway: a Raspberry Pi-class compute module in an industrial PC that controls the batteries and inverters on a site. Its control loop, `l1`, is Rust with a hard real-time thread; devices are described by Lua drivers. Around the loop run a Modbus proxy, meter fusion, network management and an operator dashboard.

## Device integration

Every brand speaks its own dialect: Solis, Deye, Sungrow, Pixii, Ferroamp, SMA, SolarEdge, Huawei, Fronius, Eastron, Acuvim, V2X chargers. Integrating them means reading the register maps, finding where the documentation is wrong, and making control commands start, hold and end cleanly.

## Grid-services testing

Batteries that sell flexibility to Svenska kraftnät must first prove it with measured data. A test runner in Blixt drives a resource through SvK's test programs (FFR, FCR-D, FCR-N, aFRR, mFRR) and writes the reports in SvK's format.

## Releases

Firmware for Zaps and Blixt gateways goes out as releases and is verified on the devices after it arrives. Zap firmware and the Lua drivers Blixt runs are signed, and the devices refuse what is not. Some gateways control batteries on the reserve market, where a deploy is a decision, not a routine.

## Data models and the cloud boundary

`srcful-data-models` is the JSON Schema contract that every producer and consumer of telemetry and control follows, from the firmware to the app. The cloud platform, NovaCore, is built by the backend team; the posts here stay on the device-facing side of it: making what Zaps and gateways send fit the contract. Blixt gateways fetch their Lua drivers from a driver registry.

## Hardware-in-the-loop testing

Firmware tests run on real hardware: a rig of Zaps paired with device simulators, driven by pytest over the devices' own APIs. Blixt changes are tested on a lab gateway against an inverter simulator.

## Field issues

A meter that disagrees with another, a state of charge that stops moving, a battery that keeps discharging after the command has ended. Several of the posts here started as one of those.

## AI agents

AI coding agents write much of the Zap firmware, against a written definition of done. One post covers what that looks like in practice, including where it went wrong.
