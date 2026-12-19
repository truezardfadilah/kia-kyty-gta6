<div align="center">

# GTA6-KytyPS5-GTA-6

### An emulator fork derived from KytyPS5, aimed at one objective: playing Grand Theft Auto VI comfortably on PC.


<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
</p>

<img width="500" height="281" alt="gta6" src="https://github.com/user-attachments/assets/646dee97-d125-470c-8db1-fb5665dabac5" />


</div>


<img width="1672" height="941" alt="GTA6-KYTY" src="https://github.com/user-attachments/assets/1b8e280d-3fc5-4465-80df-3419be4fc6ea" />


<img width="2560" height="1440" alt="GTA6-SCREEN" src="https://github.com/user-attachments/assets/71e6fbd7-1add-4383-aa7c-d186846fdf69" />





## 💻 Hardware requirements


| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit |
| **CPU** | 6 cores, AVX2 | 8+ cores, high single-thread performance |
| **GPU** | Vulkan 1.3 capable, 8 GB VRAM | 12 GB+ VRAM, recent NVIDIA / AMD |
| **RAM** | 16 GB | 32 GB |
| **Storage** | SSD, 300 GB free | NVMe SSD, 300 GB free |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> Using an SSD makes a real difference here: the game streams a lot of data, and shader cache files get written
> constantly during the first hours of play.

## Getting started

1. **Grab** the newest `KytyPS5-GTA-6-vX.Y.Z-win64.zip` package from [Releases](../../releases/latest).
2. **Unpack** it into a directory whose path is short and contains no special characters, such as `C:\Emulators\KytyPS5-GTA-6`.
3. **Install the newest GPU driver** (Vulkan 1.3 support is mandatory).
4. **Launch** `KytyPS5.exe`.

Because shaders have to be compiled and cached, the initial launch takes longer. Subsequent launches come up faster
and feel noticeably smoother.


## 🎮 Input mapping

| Action | Keyboard | Controller |
|---|---|---|
| Toggle overlay | `F1` | `Back + Y` |
| Screenshot | `F12` | `Back + X` |
| Pause emulation | `F5` | `Back + Start` |
| Toggle fullscreen | `Alt + Enter` | — |
| Reload shader cache | `Ctrl + R` | — |
| Quit | `Alt + F4` | `Back + Start (hold)` |

## Troubleshooting

<details>
<summary><b>The game does not start / crashes immediately</b></summary>

- Confirm that your GPU driver is current and supports Vulkan 1.3.
- Verify the game folder is complete and uses a supported layout.
- Remove the `cache/` directory and retry.
- Start it with `log_level = "debug"` set and attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Heavy stuttering</b></summary>

- The opening hours are the slowest ones, since the shader cache is still being built.
- Turn on `async_compile` and keep the cache on an SSD.
- Shut down overlays from other software (recording, RGB, monitoring tools).
- Try selecting the **Performance** preset.

</details>

<details>
<summary><b>Black screen or missing graphics</b></summary>

- If you have multiple GPUs, pick a different Vulkan device in the settings.
- Turn off third-party Vulkan layers (some overlays inject them).
- Include a log and your GPU model when you file an issue.

</details>

<details>
<summary><b>No sound or crackling audio</b></summary>

- Raise `latency_ms` in the audio section (try 120).
- Verify that your default Windows audio device is not in exclusive mode for another app.

</details>

<details>
<summary><b>Controller is not detected</b></summary>

- Connect the controller again before you start the emulator.
- For DualSense, use USB or a supported Bluetooth connection and pick the `dualsense` profile.


<details>
<summary><b>Will other PS5 games work?</b></summary>

They might, as the fork shares the same core, but testing is focused exclusively on GTA 6.

</details>

<details>
<summary><b>Is there a Linux or macOS build?</b></summary>

Windows is the main target. Linux support is experimental, and macOS is not supported yet.

</details>


## Architecture

<!-- SAMPLE: replace with your real module layout -->

```mermaid
flowchart LR
    G[Guest game code] --> CPU[CPU / x86-64 execution layer]
    CPU --> SYS[Kernel & syscall emulation]
    CPU --> GFX[GPU command processor]
    GFX --> SH[Shader translator + cache]
    SH --> VK[Vulkan renderer]
    SYS --> AUD[Audio backend]
    SYS --> INP[Input: XInput / DualSense]
    VK --> OVL[Overlay & frame pacing]
```

| Module | Responsibility |
|---|---|
| `core/` | Guest memory, CPU execution, syscalls |
| `gpu/` | GPU command stream, shader translation, shader cache |
| `render/` | Vulkan backend, upscaling, frame pacing |
| `audio/` | Audio output and latency handling |
| `input/` | Keyboard, XInput, DualSense |
| `launcher/` | Library, presets, bug reporter |

## Roadmap

- [x] Fork setup and CI builds
- [x] GTA 6 game profile and presets
- [x] Persistent shader cache
- [x] Performance overlay
- [ ] Stable boot to main menu on all tested GPUs
- [ ] Stable in-game performance on mid-range hardware
- [ ] Remove remaining graphical artefacts
- [ ] Audio sync in cutscenes
- [ ] Controller polish (DualSense features)
- [ ] Linux parity
- [ ] Send generic fixes upstream

Check the [issue tracker](../../issues) and [project board](../../projects) for details.

## Contributing

Contributions are welcome.

1. Fork the repository and create a branch: `git checkout -b feature/my-change`
2. Keep generic emulator fixes in **separate commits** from GTA 6 specific changes.
3. Add or update tests where it makes sense.
4. Open a pull request describing **what** changed and **how you tested it**.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) and follow the [Code of Conduct](CODE_OF_CONDUCT.md).
For larger changes, open an issue first.

## Reporting issues

Use the issue templates and include:

- build version or commit hash,
- game version,
- CPU, GPU and driver version,
- OS version,
- your settings (`config/`),
- `logs/latest.log`,
- steps to reproduce, and a screenshot or short video if relevant.

The launcher's **Create bug report** button collects most of this automatically.

> [!IMPORTANT]
> Do not post links to game files, keys or firmware in issues or discussions. Such posts will be deleted.

## Credits

- **[InoriRus](https://github.com/InoriRus/Kyty)** — the original Kyty emulator
- **[KytyPS5 contributors](https://github.com/KytyPS5/KytyPS5)** — the PS5 emulator this fork builds on
- Everyone who tests builds and files detailed reports
- [FFmpeg](https://ffmpeg.org/), [Vulkan](https://www.vulkan.org/), [Qt](https://www.qt.io/) and other open-source projects used by this fork

---

**If this project helps you, consider giving it a ⭐**

</div>