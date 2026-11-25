<h1 align="center">
  <img src="extras/livearea/pic0.png" alt="Asphalt 4: Elite Racing PS Vita Banner" width="700"><br>
  Asphalt 4: Elite Racing · PS Vita Port
</h1>

<p align="center">
  <b>Native port of Asphalt 4: Elite Racing (Gameloft) for PlayStation Vita and PlayStation TV.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-PS%20Vita%20%7C%20PS%20TV-003791.svg?style=flat-square&logo=playstation" alt="Platform" />
  <img src="https://img.shields.io/badge/Origin-iOS-000000.svg?style=flat-square&logo=apple" alt="Origin" />
  <img src="https://img.shields.io/badge/Title%20ID-PSVAER004-ff69b4.svg?style=flat-square" alt="Title ID" />
  <img src="https://img.shields.io/badge/Engine-Gameloft%20Lib3D-brightgreen.svg?style=flat-square" alt="Engine" />
  <img src="https://img.shields.io/badge/Renderer-vitaGL%20%28GLES%201.1%29-orange.svg?style=flat-square" alt="Renderer" />
  <img src="https://img.shields.io/badge/Status-WIP%20%28console%20testing%29-red.svg?style=flat-square" alt="Status" />
</p>

<p align="center">
  <a href="#-description">Description</a> •
  <a href="#-features">Features</a> •
  <a href="#-controls">Controls</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-known-issues">Known Issues</a> •
  <a href="#-building-from-source">Build</a> •
  <a href="#-credits">Credits</a>
</p>

---

## 📖 Description

An unofficial, native **iOS-to-PS Vita wrapper port** of *Asphalt 4: Elite Racing* (iOS v1.3.8, originally developed by **Gameloft**). There is no `.so` here: this port ships its own **Mach-O loader** that maps the official 32-bit iOS executable (`ASPHALT4.app`, from the 1.3.8 IPA) into PS Vita RAM and replaces the Apple frameworks it uses with native implementations on top of **vitaGL**, **openal-soft** and the Vita system libraries.

## 🎮 Status & Playability

**Status: WIP (console testing)** (VPK `01.00`, for the iOS 1.3.8 build)

On physical PlayStation Vita hardware the game boots to the menus and reaches in-race gameplay (console run #6). Steering, brake and nitro were mapped after that run and are not confirmed on console yet.

- [x] **Mach-O loader**: loads the executable at a fixed base (`MACHO_SLIDE = 0x98000000`), with rebase data generated from the IPA by `tools/macho_prep.py`. *Verified on console.*
- [x] **Graphics**: GLES 1.x → **vitaGL** (`SOFTFP_ABI=1`). The 480×320 picture is stretched to the full 960×544 screen by default; the original aspect can be selected in the options menu. *Menus and races render on console.*
- [x] **Touch**: front touch is mapped to the full-screen picture. *Pause (START) verified on console.*
- [x] **Options menu** (Select + Start): button remap, on-screen controls (L+R), screen size, filter, MSAA, FPS counter and limit. See [Port options](#port-options-select--start). *Not tested on console yet.*
- [ ] **Steering, brake and nitro**: mapped to the race's own touch zones; not confirmed on console.
- [ ] **Music and video**: BGM is converted to WAV and videos to H.264 by `tools/stage_data.sh`; not confirmed on console.
- [ ] **Trophies**: not implemented (out of scope for v1).

> [!NOTE]
> **Console testing in progress**: after run #6, only Start was confirmed to work in races. Later fixes are waiting for a console run.

---

## ✨ Features

| Feature | Status | Notes |
| :--- | :---: | :--- |
| Boots to gameplay | ✅ | Menus and in-race gameplay reached on console (run #6) |
| Graphics / renderer | ✅ | GLES 1.x via vitaGL; menus and races render on console. 480×320 picture stretched to 960×544 by default |
| Audio & music | 🧪 | BGM converted to WAV and SFX hooked to OpenAL; not confirmed on console |
| Video / cutscenes | 🧪 | Intro video converted to H.264; not confirmed on console |
| Physical buttons | 🟡 | Start verified on console. Steering, brake and nitro not confirmed |
| Analog sticks / camera | 🧪 | Left stick / D-Pad mapped to steering; not confirmed on console |
| Touch screen | ✅ | Front touch mapped to the full-screen picture; game's touch zones work |
| Button remapping / port menu | 🧪 | Select + Start options menu and `controls.txt`; not tested on console |
| Save data | 🧪 | Saves go to `ux0:data/asphalt4eliteracing/saves/`; survival across restart not confirmed on console |
| Native trophies | ➖ | Not implemented (out of scope for v1) |
| Languages | 🧪 | Follows the Vita system language (en/fr/es/de/it/ja, English fallback); not confirmed on console |
| Performance | 🧪 | 444/222/222/166 MHz clocks set at boot; FPS counter and 30 FPS cap in options. No measured figures yet |
| Online / IAP / ads | ➖ | Reachability, IGP and network calls stubbed (offline); no GameKit or StoreKit |
| PS TV | 🧪 | Not tested on PS TV |

Legend: `✅ Working (verified on console) · 🧪 Implemented, not yet verified on console · 🟡 Partial · ❌ Not working · ➖ Not applicable · ❔ Not documented yet`

---

## 🎯 Controls

Physical buttons are translated into touches on the race's own touch zones. The mapping can be edited in `ux0:data/asphalt4eliteracing/controls.txt` without recompiling.

| Input | Action | Status |
| :---: | :--- | :---: |
| **Front Touchscreen** | Game's touch zones (menus, HUD) | ✅ Working |
| **Left Stick / D-Pad** | Steering (the game's touch-steering zones) | ⚠️ Not confirmed |
| **Square (◼)** | Brake | ⚠️ Not confirmed |
| **Cross (✖) / Circle (●)** | Nitro | ⚠️ Not confirmed |
| **L / R** | Steering (same zones as the stick) | ⚠️ Not confirmed |
| **Start** | Pause | ✅ Working (console run #6) |
| **Select + Start** | Options menu (see below) | ⚠️ Not tested on console |
| **L + R** | Show/hide the game's on-screen touch controls (they keep working) | ⚠️ Not tested on console |

### ⚙️ Options

#### Port options (Select + Start)

Hold **Select + Start** in game to open the options menu. The game stays paused behind a translucent panel. **Up/Down** moves between rows, **X** changes the selected row (or assigns a new button), **Left/Right** cycles a setting, **Triangle** clears a button, and **Circle** or **Start** closes the menu and saves.

| Row | Values | Notes |
| :--- | :--- | :--- |
| One row per `controls.txt` action | the button(s) bound to it | **X**, then press the new button. If another action already uses that button, the two actions swap. **Triangle** leaves the action with no button. **Start** cancels the capture. |
| On-screen controls (L+R) | SHOWN / HIDDEN | Same as **L+R** in game. Hidden controls keep responding to touch. |
| Screen size | FULL SCREEN / ORIGINAL ASPECT | Default: full screen (960×544). Original aspect is 816×544 with side bars. |
| Screen filter | BILINEAR (SMOOTH) / SHARP BILINEAR | Default: sharp. The `pixel` filter exists in the code but is only offered when the port is built with `PORT_2D`, which this port is not. |
| Anti-aliasing (MSAA) | OFF / 2X / 4X | Applies after restarting the game. |
| FPS counter | OFF / ON | Top-left corner of the screen. |
| FPS limit | OFF (GAME) / 30 FPS | |

There is no rotation row in this port.

Settings are saved to `ux0:data/asphalt4eliteracing/options.txt` (the button bindings go to `controls.txt`). The file can be edited by hand: `filter=bilinear|sharp`, `msaa=0|2|4`, `stretch=0|1` (1 = full screen), `show_fps=0|1`, `fps_cap=0|30`, `hud_hidden=0|1`.

> [!TIP]
> `controls.txt` also accepts `SCREEN_FLIP = 1`, which rotates the picture and the touch mapping by 180 degrees.

---

## 📋 Prerequisites

To run this port on your PS Vita or PS TV, you will need:

1. A PS Vita / PS TV console running Custom Firmware (**Enso 3.60 / 3.65** recommended) with `kubridge` under `*KERNEL` in `ur0:tai/config.txt`:
   ```ini
   *KERNEL
   ur0:tai/kubridge.skprx
   ```
2. **`libshacccg.suprx`** in `ur0:data/` (extract it with **ShaRKBR33D**).
3. A legally obtained, decrypted **Asphalt 4: Elite Racing 1.3.8** iOS `.ipa` (FairPlay `cryptid 0`). Open it as a ZIP and extract `Payload/ASPHALT4.app/`. Other versions will not match `rebase.bin`.

---

## 📦 Installation

1. Install `asphalt4eliteracing.vpk` (Title ID `PSVAER004`) on your console with **VitaShell**.
2. Create the folder `ux0:data/asphalt4eliteracing/`.
3. Copy the contents of the extracted `ASPHALT4.app` folder there, as `ux0:data/asphalt4eliteracing/ASPHALT4.app/`.
4. Copy the `rebase.bin` generated by `tools/stage_data.sh` to `ux0:data/asphalt4eliteracing/`. `tools/stage_data.sh` builds the whole layout from the `.app` folder.
5. Launch the game from the LiveArea. `controls.txt`, `options.txt`, `saves/` and `logs/` are created automatically.

### Final File Structure in `ux0:data/asphalt4eliteracing/`

```text
ux0:data/asphalt4eliteracing/
├── ASPHALT4.app/          <- the contents of the .app folder (executable, data, converted music and video)
├── rebase.bin             <- rebase table generated by tools/stage_data.sh
├── controls.txt           <- optional: button mapping (see Controls); written with defaults when missing
├── options.txt            <- created automatically by the options menu
├── saves/                 <- created automatically: your save games
└── logs/                  <- created automatically: asphalt4eliteracing_NNN.log, one per run
```

---

## 🐛 Known Issues

- **Console testing in progress**: after run #6, only Start was confirmed to work in races. Later fixes are waiting for a console run.
- **Pause menu lines**: red lines in the pause menu may come from an earlier widescreen workaround that was removed; not verified on console.
- **Music switch hitch**: the background music is loaded in one piece, so a short hitch is expected between tracks.
- **Online features disabled**: reachability, IGP and network calls are stubbed (offline). GameKit and StoreKit are not linked.
- **Logs and crash dumps**: the port writes `asphalt4eliteracing_NNN.log` to `ux0:data/asphalt4eliteracing/logs/`. Crash dumps (`.psp2dmp`) are written by the system to `ux0:data/` (not to the game folder).

---

## 🔨 Building from Source

### Prerequisites

- [VitaSDK](https://vitasdk.org/) (`$VITASDK`, softfp) with `vitaGL` (vendored, built with `SOFTFP_ABI=1`), `vitashark` and `openal-soft`. <!-- TODO: confirm the full library list from `target_link_libraries` in `CMakeLists.txt`. -->
- CMake 3.14+, Python 3 (for the tools), `ffmpeg` (used by `tools/convert_media.sh`).
- The decrypted `.app` folder, linked as `game_app` in the repo root (never committed).

### Compilation Commands

```bash
git clone https://github.com/MetalSyntax/Asphalt-4-Elite-Racing-vita.git
cd Asphalt-4-Elite-Racing-vita
ln -s /path/to/Payload/ASPHALT4.app game_app

# Stage the console data: copies the .app, converts music and video, generates rebase.bin
tools/stage_data.sh

# Build eboot.bin / asphalt4eliteracing.vpk
cmake -S . -B build
cmake --build build
```

### Deploy & Debug (over VitaShell FTP)

```bash
python3 -I tools/deploy_data.py          # incremental upload of ux0_data/asphalt4eliteracing/
python3 -I tools/deploy_data.py --logs   # fetch logs and crash dumps into ./logs/
```

A crash PC in `0x98xxxxxx` minus `0x98000000` is the address in the Mach-O: look it up with `python3 -I tools/annotate.py`. Architecture and progress notes: [`PORTING_PLAN.md`](PORTING_PLAN.md) and [`port_progress.md`](port_progress.md).

---

## 📁 Project Structure

- `source/`: Mach-O loader and the Apple framework shims (`macho.c`, `patch.c`, `input.c`, `gles.c`, `uikit.c`, `coreaudio.c`, `darwin.c`, `objc.c`, `cxx.c`).
- `tools/`: data staging, media conversion, deploy and annotation scripts (`stage_data.sh`, `macho_prep.py`, `deploy_data.py`, `annotate.py`).
- `hosttest/`: the same loader built for Linux ARM32 (softfp) in Docker.
- `docs/`: generated reports (for example `docs/imports.md`, `docs/macho_report.txt`).
- `vendor/vitaGL/`: vitaGL built from source.
- `PORTING_PLAN.md`: Living plan and architecture notes.
- `port_progress.md`: Phase-by-phase progress log with the evidence for each item.

---

## 📜 Disclaimer

**Asphalt 4: Elite Racing** is a registered trademark of **Gameloft**. The work presented in this repository is unofficial and is not produced, endorsed, or sanctioned by Gameloft or any affiliated entities.

This software does NOT contain original game code, binaries, copyrighted graphics, or game assets. The authors do not promote or condone piracy in any way. To play, you must provide your own legally obtained, **decrypted** copy of the iOS `.ipa`.

---

## ☕ Support My Work

This project is **free** and will stay free. If you enjoy it, a tip from **$1** helps me keep porting games to the PS Vita:

<p align="center">
  <a href="https://ko-fi.com/metalsyntax"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi"></a>
</p>

- **Ko-fi:** [ko-fi.com/metalsyntax](https://ko-fi.com/metalsyntax)
- **PayPal:** [paypal.me/MetalSyntax](https://paypal.me/MetalSyntax)
- **Bitcoin (BTC):** `133HdCsaWxdjTfmwpgGVykByhNBV338uRc`

**Ko-fi supporters get:**
- **Early access** to new ports before their public release (test builds of upcoming projects).
- **Data preparation scripts and step-by-step guides** to set up your own game files for each new port.
- A say in which games I port next.

> Game files are never distributed. You always need your own legally obtained copy of the game.

---

## 👥 Credits

- **Asphalt 4: Elite Racing** is intellectual property of **Gameloft**.
- **MetalSyntax**: This port.
- **vitaGL** graphics library by [Rinnegatamante](https://github.com/Rinnegatamante/vitaGL).
- **kubridge** plugin by [Bythos](https://github.com/bythos14/kubridge).
- **openal-soft** project.
- The **iOS Mach-O loader** is based on [`ios-loader-boilerplate`](https://github.com/MetalSyntax/ios-loader-boilerplate) and [`Inotia2-vita`](https://github.com/MetalSyntax/Inotia2-vita).
- Special thanks to the PS Vita homebrew and porting community.

---

## 📄 License

<!-- TODO: no LICENSE file in this repository. Confirm the license of the loader code before publishing a release. -->
