# Changelog

All notable changes to Razzosx DMA Tool are listed here, newest first.
Download any version from the [Releases](https://github.com/Razzerlmao/RazzosxTool-Releases/releases) page.

---

## [1.2.0] - 2026-12-17

### Added
- **Test firmwares for 75T and 100T cards.** The Firmware Flasher now has a "Test firmware" box in step 2 with one button per card model. One click selects the right firmware and card model for you, so you can quickly check that a card flashes and boots. These firmwares are only meant for testing the card.
- Safety checks still apply: the tool confirms the card model before writing, and asks for confirmation before flashing.

---

## [1.1.0] - 2026-12-16

### Changed
- **Brand new interface.** Seven clear sections in a fixed sidebar: Dashboard, DNA ID Reader, Firmware Flasher, Speed Test, PC Requirements, Logs and Settings. Each one has its own icon, a short description on hover and a keyboard shortcut (`Ctrl+1` to `Ctrl+7`).
- **Dashboard** shows a large card status panel, quick actions for every feature, driver status with a link to install what's missing, and recent activity.
- **Firmware Flasher** is now a guided 3-step flow: the FPGA model is detected automatically, progress is shown in %, and flashing or erasing asks for confirmation first. Erasing the flash lives in a separate "Danger zone".
- **DNA ID Reader** and **Speed Test** tell you which port and driver they need, and show results in large text.
- **Settings** is grouped into Appearance, Drivers and Privacy.
- The Discord support link moved to the bottom of the sidebar, next to the card status and app version.

### Added
- **Logs** now has a search box and a "warnings and errors only" filter.
- New texts translated into all 5 languages.

---

## [1.0.0] - 2026-12-16

First public release.

### Added
- **Dashboard** with card detection and FTDI D3XX / CH347 driver status.
- **DNA ID Reader**: read the FPGA's unique DNA over JTAG, then copy it or save it to a file.
- **Firmware Flasher**: flash `.bin` firmware to Artix-7 35T / 75T / 100T cards, with a check that the file matches your card model. Erase the flash too.
- **Speed Test**: read speed and latency through LeechCore, plus a non-stop stability test.
- **PC Requirements** check: analyzes CPU, RAM, Windows version and USB controllers and tells you whether your PC is good enough for DMA (Intel N100 or better, 8 GB RAM, USB 3.0/3.1 recommended).
- **Logs** console with export to `.txt`.
- **Settings**: dark/light theme, language, and one-click installers and uninstallers for the required drivers (FTDI D3XX, CH347/CH341, Visual C++ Redistributables, DirectX).
- Languages: English, Español, Français, हिन्दी, 中文.
- Animated splash screen on startup.

### Changed
- **No login needed.** The tool opens straight away, no Discord sign-in.
- **Much smaller download:** the `.exe` went from about 263 MB to about 74 MB. Visual C++ Redistributables are now downloaded from Microsoft only when you click Install.
- More reliable driver detection, reading the real Windows driver store.

[1.2.0]: https://github.com/Razzerlmao/RazzosxTool-Releases/releases/tag/v1.2.0
[1.1.0]: https://github.com/Razzerlmao/RazzosxTool-Releases/releases/tag/v1.1.0
[1.0.0]: https://github.com/Razzerlmao/RazzosxTool-Releases/releases
