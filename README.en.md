# Eris Launcher (艾莉丝启动器)

[简体中文](README.md) | **English**

A lightweight, portable Windows desktop launcher for *Genshin Impact* focused on **FPS unlocking**, **Field of View (FOV) adjustment**, and a **zero-injection real-time performance overlay**.

> **Core Notice**: The bundled FPS & FOV core (`core/loader.exe` and `core/plugin.dll`) is sourced from the MIT-licensed open-source project [z3lx/genshin-unlock](https://github.com/z3lx/genshin-unlock) (currently bundled with v7.3.0). This repository is used exclusively for distributing prebuilt release packages and documentation.

---

## Key Features

* **Clean Game Launch & Display Presets**: Supports both CN (`YuanShen.exe`) and Global (`GenshinImpact.exe`) clients with one-click presets for Fullscreen, Borderless, 1600×900, 1280×720, or Default launch parameters.
* **FPS Unlock + FOV Adjustment (Hot-Reload In-Game)**:
  * Bypass the default 60 FPS cap with custom target frame rates (includes a gentle warning above 120 FPS).
  * Customize default FOV, transition smoothing (`fovSmoothing`), and cycle presets. In-game hotkeys: `←` / `→` to cycle FOV presets, `↓` to toggle FOV unlock anytime.
  * Changes are saved immediately and hot-reloaded into the running game without restarting.
* **Zero-Injection Real-Time Monitor & Draggable Floating Overlay**:
  * Collects metrics via OS-level interfaces (NVIDIA NVML discrete GPU telemetry + Windows ETW DXGI Present events + PDH) — **no extra DLL injected into the game**.
  * Displays real-time FPS, frame time, discrete GPU utilization / temperature / power draw, CPU usage, and memory consumption.
  * Drag the floating pill overlay anywhere on screen (position auto-saved), then right-click to lock it with click-through (`WS_EX_TRANSPARENT`) and non-activating behavior so it never steals focus.
* **Ultra-Low Memory Footprint & System Tray Support**:
  * Single-file portable app (~1 MB total package), staying around 15–35 MB resident memory.
  * Minimizes to the Windows system tray automatically when minimized or after launching the game, staying out of `Alt+Tab` when browsing guides.
* **One-Click Core Updater**: After a major game patch, click **Update Core from GitHub** in the *Advanced / Core* tab to pull the latest `loader.exe` and `plugin.dll` while preserving all your personal settings.

---

## Quick Start

1. Download `ErisLauncher-v1.3.0-win-x64.zip` from the [**Releases**](https://github.com/RoxyReira/ErisLauncher/releases/latest) page and extract it to any folder.
2. Make sure the [.NET 9 Desktop Runtime (Windows x64)](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) is installed.
3. Run `ErisLauncher.exe`, select your `YuanShen.exe` or `GenshinImpact.exe`, and click **Launch**.
4. Disable **V-Sync** inside the game's graphics settings. To enable real-time DXGI FPS tracking on the overlay, run the launcher as Administrator (or use the built-in elevate button in the *FPS & Performance* tab).

### Stability Recommendations
* Keep **Target FPS ≤ 120** (exceeding 120 FPS in certain areas such as Spiral Abyss or Chasm Underground may trigger `10310-4001` disconnects).
* Avoid switching windows while logging into the world or during Serenitea Pot loading screens.
* The FOV module is not fully compatible with PC controller layouts; disable FOV unlock if playing with a controller.
* Fully portable: all core binaries and config files live inside `core/`. Deleting the folder removes everything cleanly.

---

## Disclaimer

The bundled FPS and FOV module interacts with the game process via DLL injection and memory modification, which may violate the game's Terms of Service and carry a risk of account restriction. This tool is provided for personal educational and quality-of-life use only — use at your own discretion.
