# Regaliant 0.2.3 — profile for GTX 1080 8 GB + 16 GB RAM

Unofficial settings profile and installer for **Regaliant 0.2.3**, a PC port of **Demon's Souls (Remake)** for Windows x64. Tested on GeForce GTX 1080 8 GB, Ryzen 5 5500, 16 GB RAM, 1920×1080.

> **Important**
> - This is an **unofficial fan port**, not affiliated with Sony, Bluepoint Games or FromSoftware.
> - **Game files are not included** in this repository or its releases. You need your own copy of Demon's Souls for PS5 (PPSA01341 or PPSA01342, version 01.007.000); `eboot.bin`, `libc.prx` and `libSceNpCppWebApi.prx` must be decrypted — see [README.txt](README.txt) for details.
> - The port is distributed under the **GPL-3.0-or-later** license. Source code and bug reports: [SulphurS16/Regaliant](https://github.com/SulphurS16/Regaliant).
> - Online features (messages, invasions, co-op) are unavailable; the game runs offline.

## What's inside

- `Regaliant_0.2.3_Setup.exe` — installer (choose install folder, shortcuts, uninstaller, no administrator rights required);
- `settings/diagnostics.txt` and `settings/pcsettings.txt` — ready-to-use profile for 8 GB VRAM;
- `README_RU.txt` — full Russian documentation (installation, controls, warnings);
- `README.txt` — official developer documentation and license text;
- `upscalers/` — AMD FSR, Intel XeSS and NVIDIA Streamline with their licenses.

The installer is also available under **[Releases](../../releases)**.

## Quick start

1. Run `Regaliant_0.2.3_Setup.exe` (SmartScreen → "More info" → "Run anyway").
2. Keep the **"Recommended settings for 8 GB graphics cards"** checkbox enabled — files from `settings/` are copied to `%APPDATA%\Regaliant\` (existing files are saved as `.bak`).
3. Run `regaliant-launcher.exe`, select your game folder or `.zar` archive on the **Game** tab, then click **Play**.
4. The first shader preparation may take **an hour or more** (Shaders tab).
5. Before playing, close programs that use video memory (hardware-accelerated browser, video, other games).

## Settings profile

| Setting | Value |
|---|---|
| Anti-Aliasing | TAA (FSR/DLSS/XeSS off) |
| Render Scale | 75% → 1444×812 render, 1920×1080 output |
| Detail | High: Geometry Detail — PS5, maximum shadow distance, texture filtering — 0 |
| Other | 30 FPS, borderless 1920×1080, HDR on, Bloom/Vignette off, Motion Blur Fix — No Blur |
| `diagnostics.txt` | `DS_VRAM_HIGH=75`, `DS_VRAM_LOW=65`, `DS_VRAM_OTHERS=1024`, `DS_MIRROR_COLD=300`, `DS_GPU_DETILE=0`, `DS_TOP_OUT=1`, `DS_RENDERER=main` |

`DS_TOP_OUT=1` renders large block-compressed textures (≥512 px) at half resolution (LOD 1) — the price of stability on 8 GB VRAM.

## Performance

- **World 1-1** — runs steadily.
- **1-2** — lags, but the boss fight is tolerable.
- **2-1** — lags, but is tolerable.
- 30 FPS is the game's own cap; it does not go higher.
- Short hitches remain when a new area loads for the first time (textures, mirror pages, pipeline compiles); they cannot be removed completely with settings on 8 GB.
- On GTX 10xx cards the native renderer does not work in 0.2.3 (ERROR_DEVICE_LOST, issue #66) — the main renderer is used.

If you want more FPS (25–30) at the cost of a softer image: in `SETTINGS → PC` set **Anti-Aliasing: FSR** and **Upscaling: Performance** (960×540 render). With FSR we observed fog and torch particles mixing, so this profile uses TAA.

## Links

- **Regaliant developer:** https://github.com/SulphurS16/Regaliant
- **Bug reports:** https://github.com/SulphurS16/Regaliant/issues
- **Full Russian documentation:** [README_RU.txt](README_RU.txt)
- **Official README and licenses:** [README.txt](README.txt)
- **Upscaler licenses:** `upscalers/*.license*`

Do not redistribute game files, saves, keys or logs containing personal paths with the port.
