<div align="center">

# Infamous 2 Static Recompilation — Vulkan Runtime for Windows 11

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://muhammadalp519191-arch.github.io/infamous-2-port/)

[![licence](https://img.shields.io/badge/LICENCE-CC--BY--SA--4.0-84cc16?style=plastic&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-5.1%2B_%2F_7%2B-a3e635?style=plastic&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/INSTALLS-847-65a30d?style=plastic&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/STARS-4.5%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/CHECKS-PASSING-2ea44f?style=plastic&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WINDOWS_10_%7C_11-4d7c0f?style=plastic&labelColor=0d1117)]()

</div>

---

Infamous 2 Port recompiles your own copy of the game through static recompilation and renders it natively on Windows and Linux via Vulkan, with no emulator layer and no bundled game files. The title targets native resolutions up to 4K, integrates NVIDIA DLSS and DLAA alongside AMD FSR for temporal upscaling and anti-aliasing, and exposes quality presets, adjustable detail distances, and HD texture pack support through an in-game settings menu. Rendering, input, and windowing run on SDL3 with broad controller compatibility, while per-title performance profiling builds a version tuned to your specific CPU. Playable configurations are generated entirely from your own copy of the game, and the project ships no game content of its own.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

Static recompilation converts your own copy of the game into a native x86-64 executable at install time, so the port runs as real PC code rather than through emulation. The build is generated locally on your machine from your disc image or package; no game content is bundled or distributed with the project.

**Vulkan rendering backend.** All drawing goes through a native Vulkan renderer with explicit command buffers, descriptor sets, and pipeline caching. The render path supports arbitrary internal resolutions, from the game's original output up to 4K and beyond, with proper aspect-ratio handling for 16:10, 21:9, and 32:9 displays.

**Resolution and frame-rate independence.** Internal resolution, window size, and frame pacing are decoupled from the original 720p/30 Hz targets. The renderer runs at your display's refresh rate, and game logic is stepped against a fixed timestep so physics, animation, and scripting remain deterministic at any frame rate.

**Upscaling and anti-aliasing.** Temporal upscalers (DLSS on supported NVIDIA hardware, FSR on AMD and other GPUs) and spatial anti-aliasing are selectable at runtime. Native-resolution modes remain available for users who prefer no reconstruction.

**On-the-fly settings.** Resolution, upscaler selection, and quality presets can be changed without restarting the process. A quality preset ties individual settings (shadow resolution, level-of-detail distances, traffic density, texture streaming budgets) to a single tier so the configuration stays coherent.

**Controller support.** Input is handled through SDL3, with simultaneous support for XInput, DualShock/DualSense, Switch Pro, and generic HID gamepads. Bindings are remappable, and dead zones, trigger curves, and rumble intensity are configurable per device.

**Asset and modification pipeline.** The port reads the original game archives directly and applies override layers from a user-managed directory. Texture replacements, model swaps, and script overrides are loaded without repacking the base archives, and load order is resolved deterministically at startup.

**HD texture streaming.** High-resolution texture packs are supported through a streaming budget that scales with available VRAM. Lower-memory GPUs automatically downscale individual mips rather than failing to load, keeping memory use bounded.

**Extended tuning controls.** Level-of-detail distance, shadow cascade ranges, depth-of-field resolution, and particle budgets are exposed as independent sliders rather than fixed presets, allowing fine-grained trade-offs between visual fidelity and performance on a per-scene basis.

**Save and profile compatibility.** The port reads and writes the original save format, so existing progress carries over. Trophies are tracked natively and surfaced through an in-game overlay. Optional gameplay modifiers and unlock adjustments are available from a dedicated settings page and persist across sessions.

**Cross-platform parity.** The same recompiled codebase targets Windows and Linux, including Steam Deck, with identical rendering behavior and settings coverage on both. Window management, audio output, and controller enumeration all run through SDL3 on both platforms.

**Deterministic, incremental rebuilds.** The install-time recompiler caches translation units, so re-runs after an update only rebuild what changed. Builds are reproducible from the same source inputs, and a profile-guided optimization pass can be enabled during install to tune hot paths for the host CPU.

## How It Works

Static recompilation translates the original machine code of your own copy into native x86-64 instructions ahead of time, producing a self-contained PC executable that runs directly on your hardware. No emulator layer, no instruction-by-instruction interpretation, and no runtime translation overhead sit between the game logic and your CPU. The result is a native build that behaves like any other Windows or Linux application.

The pipeline runs in two stages. First, the builder ingests your legally owned game data and lifts the original PowerPC routines into an intermediate representation, resolving branches, function boundaries, and data references across the whole binary. Second, it lowers that representation into optimized C++ and compiles it with your system toolchain, emitting a single executable tuned for your machine. Assets, audio, and configuration remain in their original containers and are read by the recompiled runtime as needed.

Rendering is handled through a Vulkan backend. The port reimplements the original graphics pipeline against modern Vulkan APIs, which unlocks native resolutions up to 4K, widescreen aspect ratios, and programmable post-processing without touching the game's logic. Upscaling hooks, including temporal and spatial solutions, are integrated at the presentation stage, so image quality and performance scale with your GPU rather than a fixed console target.

Input, audio, and windowing are abstracted behind a platform layer built on SDL3, giving consistent controller support, display handling, and sound output across Windows and Linux, including Steam Deck. Settings for resolution, quality presets, effects, and accessibility options are exposed through an in-game overlay and a launcher, with changes applied without restarting where the pipeline permits.

Because the build is derived entirely from your own copy on your own PC, no game files, assets, or compiled builds of the title are distributed with the project. The builder verifies your data, performs the translation locally, and links the result against the port's runtime libraries. Everything the game needs to run is produced on your machine from the copy you already own.

## Compatibility

The port targets 64-bit Windows 10/11 and 64-bit Linux distributions from or newer (glibc 2.35+), including SteamOS 3.5, Bazzite, Ubuntu 22.04, Debian 12, Fedora 36 and Arch. A Vulkan-capable graphics driver is required; Mesa and NVIDIA's proprietary driver both satisfy this on desktop systems. On the Steam Deck, run the installer from Desktop Mode first, then launch from Game Mode as needed.

Processor support spans a wide range. inspects the host CPU and selects the appropriate build: a fast-path build for processors with AVX2, and a separately compiled variant for older hardware such as Sandy Bridge, Ivy Bridge and AMD FX. Either way, the game is compiled locally from your own copy, so the resulting binary matches your machine rather than a fixed target.

Graphics-side compatibility is equally broad. The renderer runs on Vulkan and supports upscaling through NVIDIA DLSS and DLAA on RTX cards, and AMD FSR 3.1 (with FSR 4 on supported AMD hardware) on any Vulkan-capable GPU. An Auto mode selects the best available upscaler for the detected card, and resolution plus upscaler can be changed mid-session without a restart. Intel integrated graphics are supported, with fixes included for previously dark or corrupted output.

Display configurations cover 4:3, 16:10, 16:9, 21:9 and 32:9 aspect ratios at native resolutions up to 4K. Controllers are handled through SDL3, which recognizes PlayStation, Xbox and generic gamepads, as well as the Steam Deck's built-in controls. Window, sound and input all share the same SDL3 layer on both Windows and Linux, which keeps behavior consistent across platforms.

For Linux and Steam Deck users, the game folder may either be referenced in place (saving roughly 14 GB) or copied into the port's directory for a fully self-contained install. DLC unlock files are detected automatically when present in a local `dlc` folder. The optional optimize-for-this-PC pass tunes the build to your specific hardware, and falls back to the standard build if any stage fails, so compatibility is never reduced by opting in.

## FAQ

## FAQ

**Does the port ship with the game?**
No. Nothing in this project contains, mirrors, or redistributes game content. The port is a static recompiler toolchain: it takes the copy of the game you already own, translates the original machine code into native x86-64 on your own machine, and links it against a Vulkan renderer. If you have no copy, the toolchain has nothing to compile.

**Which copies of the game does the recompiler accept?**
Retail discs, disc images, and PSN packages are all recognised. The utility identifies the region and revision before doing any work, so you will know whether your copy is supported before a single byte is translated. Revision 1.04 is the reference target; older revisions are detected and reported rather than silently miscompiled.

**Is an emulator involved at runtime?**
No. Static recompilation is a build-time transformation, not interpretation. The output is ordinary native code: no instruction decoder, no JIT, no per-frame translation overhead. The result behaves like a natively compiled application, which is why Vulkan presentation, upscaling, and controller handling are integrated directly rather than layered around an emulation sandbox.

**What are the system requirements?**
A 64-bit CPU, a Vulkan-capable GPU with current drivers, and a or-later Linux (glibc 2.35 or newer) or Windows 10/11. AVX2 is optional: the recompiler detects the host CPU and emits a build appropriate to it, so older microarchitectures are supported with a modest throughput trade-off. Expect roughly 10 GB of working space, plus additional room if you copy the game into the port's directory.

**How does the build process work?**
The utility copies your game into the port's folder, runs the static recompiler over the game's executable code, and compiles the generated sources with the host toolchain. An optional profile-guided optimisation pass compiles instrumented code, replays a deterministic in-engine route, and recompiles using the collected profile; the profile never leaves your machine. The Windows path uses a prebuilt engine binary, while Linux builds the engine as well.

**What rendering features are exposed?**
Vulkan presentation up to native 4K, with NVIDIA DLSS, DLAA, and AMD FSR 3.1 (FSR 4 where the GPU supports it) selectable at runtime, including resolution and upscaler changes without a restart. The settings surface is organised into eleven pages, mirrored between the launcher and the in-game overlay, with a single Quality preset spanning Low through Ultra. An optional HD texture package can be installed alongside the base game and is read from a dedicated folder.

**Does the port tolerate tuning and user modification?**
Yes. The overlay exposes a range of advanced toggles, including karmic boost unlockers, persistent power unlocks, lightning recolouring, and level-of-detail distance scaling. Texture and data modifiers are loaded from a dedicated directory, and the manifest is validated at startup so a malformed modification is reported instead of crashing the build. All such tuning is applied to your own compiled copy.

**Are saves and settings preserved across updates?**
Yes. Saves and configuration live in the port's directory and are untouched by the updater. Re-running performs an incremental rebuild and retains user data; reinstalling over an existing folder is the supported repair path.

**My antivirus flags the utility. What should I do?**
The utility is a self-contained build tool that writes executables into its own folder, which heuristic scanners sometimes treat as suspicious. Compare its checksum against the published release assets; if it does not match, discard it. If it does, allow it locally and proceed. The tool requests no administrator rights and installs nothing outside its own directory.

## Disclaimer

This project performs a static recompilation of the inFAMOUS 2 executable from a copy of the game that you own and supply. No game assets, executables, or copyrighted files are bundled, hosted, or distributed with this repository, and none are downloaded from third parties.

You must own a legitimate copy of inFAMOUS 2 to use this software. The build process reads from your game folder, disc image, or package file, generates native code on your machine, and stores the result locally. You are solely responsible for how you obtain and use your copy, and for complying with any agreement that governs it.

The generated binaries and any intermediate files produced by the build process are for your own personal use only. Redistributing generated binaries, sharing build outputs, or using this project to distribute game content is not supported and is not permitted by this project.

This software is provided "as is", without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and noninfringement. The authors and contributors accept no liability for any claim, damages, or other liability arising from the use of this software or from the operation of the recompiled output.

Compatibility, performance, and stability may vary across hardware, driver versions, and operating systems. Report issues with reproduction steps; no guarantee of fixes or support is made.

This is an unofficial, community-driven project. It is not affiliated with or endorsed by the original developer, publisher, or any of their subsidiaries or partners. All trademarks and copyrights remain the property of their respective owners.

Modifications, enhancement settings, advanced options, and tooling exposed by this project are provided for legitimate personal use with your own copy of the game and must not be used to circumvent purchase, licensing, or distribution.

## License

This project is distributed under the MIT License. The license grants permission to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject to inclusion of the original copyright notice and this permission notice in all copies or substantial portions of the software.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

This license applies solely to the port's own source code, build tooling, launcher, and documentation. It does not cover, and confers no rights over, any game content, assets, or proprietary materials belonging to the original title's rights holders. Users are required to supply their own licensed copy of the game; the port performs static recompilation locally on the user's machine and distributes no game data of any kind.

Contributions submitted to the project are accepted under the same MIT terms. Redistributions of modified builds must retain the copyright notice, this permission notice, and the disclaimer above, and must clearly identify any changes made to the original source.