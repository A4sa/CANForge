
 <p align="center">
  <img src="assets/canforge-banner.png"
       alt="CANForge - Open-Source Vehicle CAN Bus Analyzer"
       width="100%">
</p>

<h1 align="center">CANForge</h1>

<p align="center">
  <strong>Open-Source Vehicle CAN Bus Analyzer & Diagnostics Platform</strong>
</p>

<p align="center">
  Cross-platform CAN monitoring, data logging, OBD-II diagnostics, signal decoding, and vehicle-data integration.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C++-17-00599C?logo=cplusplus&logoColor=white">
  <img alt="UI" src="https://img.shields.io/badge/UI-QML%20%2B%20Qt%206-41CD52?logo=qt&logoColor=white">
  <img alt="Build" src="https://img.shields.io/badge/Build-CMake-064F8C?logo=cmake&logoColor=white">
  <img alt="Platforms" src="https://img.shields.io/badge/Platforms-Linux%20%7C%20Windows-lightgrey">
  <img alt="Status" src="https://img.shields.io/badge/Status-Early%20Development-orange">
</p>



## Overview

**CANForge** is an open-source desktop application for automotive engineers, embedded developers, and vehicle diagnostics enthusiasts.

The project aims to bring CAN bus monitoring, capture, logging, diagnostic communication, and vehicle-signal analysis into one cross-platform engineering tool. Its initial hardware target is the Waveshare USB-CAN-A adapter, with an architecture intended to accommodate additional adapter backends over time.

> **Development status:** CANForge is under active development. The capabilities described here represent project scope and roadmap, not a claim that every feature is already implemented or validated.

## Feature 

| Module | Scope |
|---|---|
| CAN Monitor | Live frame inspection, timestamps, IDs, DLC, payload, filters |
| Data Logger | Session recording, capture metadata, CSV export, replay |
| OBD-II Diagnostics | Diagnostic requests, supported PID decoding, DTC information |
| Vehicle Dashboard | Visualization of available decoded vehicle parameters |
| Signal Analysis | Signal decoding, plots, and time-based inspection |
| Vehicle Profiles | Vehicle metadata and configurable signal definitions |
| UDS Diagnostics | Selected diagnostic services and workflows |
| Device Manager | Adapter discovery, connection state, communication settings |

Diagnostic parameters and signals depend on the vehicle, ECU, adapter, and supported protocol. Manufacturer-specific signals require validated vehicle-specific definitions.

## Architecture

CANForge uses a hybrid C++ and Python architecture:

<p align="center">
  <img src="assets/hardware/Waveshare_USB_to_CAN-A_Adapter.jpg"
       alt="Waveshare USB-CAN-A adapter"
       width="65%">
</p>

### Initial hardware communication path

```text
Vehicle CAN Network
       |
       | CAN_H / CAN_L
       v
Waveshare USB-CAN-A
       |
       | Adapter serial protocol over USB
       v
Host serial device
  Ubuntu: /dev/ttyUSB*
  Windows: COM*
       |
       v
C++ transport and packet parser
       |
       v
Normalized CAN frames
       |
       v
Python application services
       |
       v
PySide6 user interface
```

The Waveshare USB-CAN-A exposes a USB serial interface to the host. It should not be assumed to register as a native SocketCAN `can0` interface. CANForge must implement the adapter's documented serial protocol to convert received serial packets into CAN frames.


## Hardware

Initial hardware integration target: **Waveshare USB-CAN-A**.

<p align="center">
  <img src="assets/hardware/Waveshare_USB_to_CAN-A_Adapter.jpg"
       alt="Waveshare USB-CAN-A adapter"
       width="65%">
</p>

Host device naming:

| Operating system | Serial device |
|---|---|
| Ubuntu Linux | `/dev/ttyUSB*` |
| Windows | `COM*` |



## Supported platforms

The intended desktop targets are:

| Platform | Target |
|---|---|
| Ubuntu Linux | 20.04, 22.04, 24.04, 26.04 |
| Windows | Windows 10, Windows 11 |
| Architecture | x86_64 initially |

Platform support is subject to build and runtime validation. Linux packages must use a compatible system-library baseline. Windows packages will include the required application dependencies.

## Installation

Prebuilt installers and platform-specific installation instructions will be published with releases.

Until the first release is available, CANForge is intended for source-based development. Build instructions will be maintained in the project documentation as the build system and application modules are implemented.

## Usage

The planned workflow is:

1. Connect a supported USB-CAN adapter.
2. Launch CANForge.
3. Select the detected adapter and configure communication settings.
4. Start CAN monitoring.
5. Apply filters or inspect individual frames.
6. Record a capture session.
7. Export data or review the recorded session.
8. Use supported diagnostic features when connected to a compatible vehicle or test environment.

Exact workflows and supported settings will be documented as features are implemented.


---

<p align="center">
  <strong>CANForge — Capture. Decode. Analyze.</strong>
</p>

 
