# nainland

Windows Dynamic Island desktop overlay built with Rust and Slint.

## Overview

`nainland` is a closed-source desktop utility for Windows featuring a modular overlay and settings panel with 12 modules:

1. **Music** — Playback controls with synchronized lyrics and audio visualizer
2. **Live Activities** — Real-time indicators for battery, Wi-Fi, Bluetooth, USB drives, Caps Lock, and mic/camera
3. **Shelf** — Quick drag-and-drop file holder
4. **Clipboard** — Clipboard history with recent items and quick-save
5. **System Monitor** — CPU, memory, GPU, network graphs, and top processes
6. **Clock & Calendar** — Clock, weather, calendar, timer, and stopwatch
7. **Prayer Time** — Prayer schedule, solar arc, Hijri offset, and adzan alerts
8. **Calculator & Currency** — Built-in calculator and live currency converter
9. **Stocks** — Watchlist and interactive price charts
10. **AI Chat** — Unified interface for local AI CLI tools
11. **Find on Screen** — On-screen text search and navigation
12. **Screen Tools** — Screenshot, color picker, OCR, and QR scanner

## Downloads & Verification

Official Windows binaries and checksums are published via GitHub Releases (`nain-studio` / releases page).

* Verify installer/binary integrity using **SHA-256** before running:

  ```powershell
  Get-FileHash .\nainland.exe -Algorithm SHA256
  ```

## License

Copyright © 2027 nain-studio. All Rights Reserved.

This repository contains showcase assets and documentation only. No source code license is granted; copying, modifying, distributing, or reverse engineering the software or assets is not permitted without explicit written permission.
