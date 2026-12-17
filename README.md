<div align="center">

# Razzosx DMA Tool

**All-in-one Windows utility to set up, flash, test and diagnose DMA FPGA cards.**

[![Download](https://img.shields.io/github/v/release/Razzerlmao/RazzosxTool-Releases?label=Download&style=for-the-badge)](https://github.com/Razzerlmao/RazzosxTool-Releases/releases/latest)
[![Changelog](https://img.shields.io/badge/Changelog-see%20what's%20new-2ea44f?style=for-the-badge)](CHANGELOG.md)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D6?style=for-the-badge&logo=windows)

</div>

---

## What is it?

Razzosx DMA Tool is a single `.exe` that gathers everything you need to get a DMA card working in one place: driver checks, firmware flashing, FPGA DNA reading, speed and stability tests, and a PC requirements check. No command line, no hunting for separate tools.

It supports **Xilinx Series-7 FPGA DMA cards (Artix-7 35T / 75T / 100T)** connected through **FT601 (FTDI D3XX)** for data and **CH347** for JTAG.

## Features

| Section | What it does |
|---|---|
| **Dashboard** | Detects the connected card and shows the status of the FTDI D3XX and CH347 drivers at a glance, with quick actions. |
| **DNA ID Reader** | Reads the FPGA's unique DNA over JTAG. Copy it or save it to a file in one click. |
| **Firmware Flasher** | Flashes a `.bin` firmware in 3 guided steps. It checks that the file matches your card model (35T/75T/100T) before writing, so you don't end up with a card that won't boot. Also lets you erase the flash. |
| **Speed Test** | Measures read speed and latency through LeechCore. Includes a stability test that runs non-stop until you stop it. |
| **PC Requirements** | Analyzes your CPU, RAM, Windows version and USB controllers and tells you whether the PC is good enough for DMA. |
| **Logs** | Full application console with search and export to `.txt`. |
| **Settings** | Dark/light theme, language, and one-click installers for the required drivers (FTDI D3XX, CH347/CH341, Visual C++ Redistributables, DirectX). |

**Languages:** English, Español, Français, हिन्दी, 中文.

## What's new

See the [**changelog**](CHANGELOG.md) for everything that has been added to the tool, version by version.

## Requirements

- Windows 10 or 11, **64-bit** (ARM PCs are not supported)
- Intel N100 processor or better
- 8 GB of RAM or more
- USB 3.0 / 3.1 port (recommended)
- Administrator rights (the tool asks for them on launch, needed to talk to the drivers)

No need to install .NET: the executable is self-contained.

## Download & usage

1. Go to the [**latest release**](https://github.com/Razzerlmao/RazzosxTool-Releases/releases/latest) and download `RazzosxTool.exe`.
2. Run it and accept the administrator prompt.
3. If the Dashboard shows a missing driver, install it from **Settings → System dependencies**.
4. Connect your card and use the section you need.

> Windows SmartScreen may warn about an unknown publisher the first time. Click **More info → Run anyway**.

## Privacy

The tool sends usage stats used to detect failures: when it opens, which feature you use and its result, errors, your Windows user name, basic hardware specs (CPU, GPU, RAM, Windows version), the country from your Windows settings and a hashed device ID. This can't be turned off. It does **not** send your IP, your real location or your running programs. Full details are shown in **Settings**.

## Support

Questions or problems? Join the Discord from the link in the app's sidebar, and attach your exported logs (**Logs → Export Logs**).

---

<sub>Razzosx DMA Tool is closed-source. This repository only hosts the documentation and the official releases.</sub>
