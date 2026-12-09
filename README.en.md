# LMScenova - Larp

[Português](README.md) · **English**

**Unofficial port of [larp](https://github.com/larpcity/larp) for AMD Radeon RX 580 8 GB graphics cards.**

> **Experimental version.** Expect stutters, low fps and errors. This package is **not** an official LarpCity release: please don't ask them for support with it.
>
> **No game files are included.** You need your own copy (build 1.0.2.1).

This repository only holds the ready-to-download release (in the **Releases** tab) and this explanation. The source of the changes ships inside the zip itself, in the `codigo` folder.

The launcher and the in-package text files are in Brazilian Portuguese.

---

## Contents

- [What it is](#what-it-is)
- [Requirements](#requirements)
- [Installing and playing](#installing-and-playing)
- [The launcher](#the-launcher)
- [The first run is slow](#the-first-run-is-slow)
- [Keys](#keys)
- [Options and graphics](#options-and-graphics)
- [Updates](#updates)
- [Known issues](#known-issues)
- [Reporting a problem](#reporting-a-problem)
- [Package folders](#package-folders)
- [How it works inside](#how-it-works-inside)
- [FAQ](#faq)
- [Licenses and source code](#licenses-and-source-code)

---

## What it is

**larp** is a free program that runs the Xbox Series version (build 1.0.2.1) of the game on a PC. It plays the console's part: it loads the Xbox executable, answers the system's calls and translates the graphics for the PC's card.

The official larp needs a modern card. The RX 580 (Polaris architecture, from 2017) lacks several features it uses, so the official larp refuses this card. **LMScenova - Larp** is a package that brings together:

- larp with changes for the RX 580, renamed `Scenova-Larp.exe`;
- a modified **vkd3d-proton 3.2**, which runs the graphics through Vulkan;
- **DXVK** (only `dxgi.dll`);
- a **launcher** (`LMScenova-Larp.exe`) that replaces the `.cmd`/`.ps1` scripts: it picks the game folder, starts the game with the right settings and shows errors in a window.

## Requirements

| | |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Graphics card | AMD Radeon RX 580 **8 GB** (the only one tested), with a recent AMD Adrenalin driver |
| Game | **Your own** copy of the Xbox Series version, **build 1.0.2.1** |
| Disk | About **6 GB free** for the shader cache |
| .NET | .NET Framework 4.8 (included in Windows 10 1903 or newer and in Windows 11) |

## Installing and playing

1. Download the latest zip from this repository's **Releases** tab.
2. Extract the **whole** zip to a folder of your own, for example `D:\Games\LMScenova-Larp`.
   - Don't use `Program Files`.
   - Don't extract it inside the game's folder.
   - Don't open the launcher straight from inside the zip.
3. Open **`LMScenova-Larp.exe`**.
   - If Windows shows *"Windows protected your PC"*, click **More info** and then **Run anyway**. The warning appears because the launcher has no digital signature.
4. The first time, the launcher opens the folder picker. Point it at the folder holding `game_scarlett_master.exe`. If you pick the folder above it, it finds it too. The choice is saved.
5. Click **Jogar** (Play).

After that, just open `LMScenova-Larp.exe` and click **Jogar**.

To uninstall, delete the folder. Keep the `data` folder first if you want to keep your saves.

## The launcher

The launcher has four pages in the left menu.

It speaks **English and Portuguese**: it follows your Windows language (Portuguese if Windows or its regional format is Portuguese) and the **PT / EN** switch at the top of the window changes it at once. Below, the Portuguese names come with the English ones in brackets.

### Jogar (Play)

- **Status:** "Pronto para jogar" (ready), "Jogo aberto" (game running) or what's missing (for example, choosing the game folder).
- **Game folder:** the chosen path and the **Trocar** (change) link.
- **Jogar button:** starts the game. While the game runs, the launcher stays minimized and comes back when the game closes.
- **Quick settings:** console (Series S or Series X) and frames per second (30, 40 or 60).
- **In-game keys** and a notice with the known issues.

When the game closes with an error, the launcher shows a notice at the top with the reason, the error code and the last line of the log, plus the **Juntar os logs** (collect logs) and **Abrir a pasta de logs** (open logs folder) buttons. If the card hung ("device removed"), the notice says so.

### Opções (Options)

- **Console:** Series S (recommended for 8 GB, uses less video memory) or Series X.
- **Frames per second:** 30, 40 or 60. On the RX 580 the game rarely goes above 18, so 30 is the steadiest.
- **Memory for textures and models (MB):** leave it at `default`. Only a number below the game's own (3977 on Series S, 6236 on Series X) changes anything, for example 2000, if video memory fills up.
- **Graphics:** the **Voltar às opções leves da RX 580** button recreates the light graphics settings (keeping a copy of the previous ones). **Abrir o settings.ini** opens the game's settings file.
- **Game folder:** shows and changes the folder.

All of this is saved in `options.ini` and applies from the next **Jogar**.

### Relatar problema (Report a problem)

The **Juntar os logs** and **Abrir a pasta de logs** buttons. See [Reporting a problem](#reporting-a-problem).

### Licenças (Licenses)

What ships in the package, the license of each part, and buttons to open the `licencas` and `codigo` folders and the LEIAME (readme).

## The first run is slow

The game uses tens of thousands of *shaders* (the programs the graphics card runs to draw). larp translates each one for the PC's card the first time the game needs it, and the AMD driver then compiles the result.

- On the first run, the menu and the start of the game **stutter a lot**, and some things take a while to appear.
- **Don't close it halfway.** Whatever is finished is kept in the `cache` folder, and every time you play it gets faster.
- On the gray screen at the start, press **Enter** (or **Start**/**A** on a controller).

## Keys

| Key | What it does |
|---|---|
| **F10** | Game options and graphics |
| **F9** | Performance panel (shows the real fps) |
| **F7** | First person |
| **Enter** | Leaves the gray screen at the start |

Keyboard and mouse work out of the box. To change the keys, copy `controls.example.ini` to `controls.ini` (same folder) and edit it.

> External fps counters (the AMD overlay, for example) show the rate at which frames are presented, not the game's real fps. Use **F9**.

## Options and graphics

The first time you play, the launcher creates the light graphics preset the RX 580 was tested with (the file `data\7952987A\settings.ini`):

- FSR in performance mode;
- FSR sharpening **off**;
- textures two levels down (without this the card's memory fills up and textures disappear);
- no motion blur and no frame generation;
- shadows, lighting, reflections, water, trees, hair, particles, volumetrics and ray tracing at **minimum**;
- less detail in the distance (`object_detail_distance 0.5`), less grass (`grass_lod 0.25`) and no tiny objects (`small_cull_threshold 4`): fewer draws per frame.

The resolution stays the game's own, and the frame rate comes from the launcher.

Change whatever you like in **F10**. The **Voltar às opções leves da RX 580** button, on the Options page, goes back to this point.

## Updates

When a new version is out, the launcher shows **"Nova versão disponível"** (new version available) with an **Atualizar agora** (update now) button.

- It downloads the new version from this repository's **Releases** tab, checks the file (SHA-256) and swaps in what changed.
- It keeps a copy of every replaced file until it finishes. If anything fails, the current version stays as it was.
- Your **saves** (`data`), the **cache**, the **logs** and **your options** stay.
- Close the game before updating.

To find out whether there's a new version, the launcher asks GitHub when it opens. It **sends none of your data**. Without internet it simply doesn't tell you, and **Jogar** works as usual.

## Changelog

What changed in each version is in [CHANGELOG.txt](CHANGELOG.txt) (Portuguese: [NOVIDADES.txt](NOVIDADES.txt)). The launcher shows the new version's part right after an update.

## Known issues

- **Performance:** runs at about **9 to 18 fps**, depending on the place (**10 to 11** in the city). Places with many objects are the heaviest.
- **The card may hang:** between **6 and 13 minutes** of play, with video memory nearly full, the card sometimes hangs (*device removed*) and the game closes. The cause is still being investigated. Your save is still there: open it again from the launcher.
- **White at the start:** at 1920x1080 the picture turns white for 1 to 2 minutes after entering the world, then comes back by itself.
- **Don't turn on "Tinted see-through shadows"** in the F10 menu: the game crashes.
- **White screen:** keep FSR sharpening (`upscaler_sharpening`) **off**. In one test it turned the whole screen white.
- **Lighting:** the card has no ray tracing, so indirect light is an approximation. Some places may look darker or brighter than on the console.
- **Only tested on an RX 580 8 GB.** Other Polaris cards (RX 470, 480, 570, 590) may or may not work. 4 GB cards probably don't have enough memory.

## Reporting a problem

Right after the problem, without starting the game again:

1. In the launcher, go to **Relatar problema** and click **Juntar os logs**. The zip lands in the `logs` folder, **without your Windows user name**.
2. Send the zip to whoever gave you LMScenova - Larp, or open an [issue](../../issues) here.
3. Say your graphics card, driver version, processor and what happened (and after how long in game).

## Package folders

| Folder or file | What it is |
|---|---|
| `LMScenova-Larp.exe` | The launcher |
| `bin\` | larp (`Scenova-Larp.exe`), vkd3d-proton, DXVK and what they use (FSR, Agility SDK, Visual C++ runtime, replacement shaders) |
| `cache\` | Shaders already built. Created on the first run; it can grow past 5 GB |
| `pipelines\` | The list of shaders the game really uses. The launcher adds it to `cache\` so they are compiled first |
| `data\` | **Your saves** and the game's settings. **Don't delete it** |
| `logs\` | Logs of the last session and the report zips |
| `licencas\` | Licenses of the programs in the package |
| `codigo\` | The changes made for the RX 580, the launcher's source and how to build everything |
| `options.ini` | Launcher options (console, fps, memory) |
| `controls.example.ini` | Template for changing the keys |
| `BUILD.txt` | Which source each file came from, with SHA-256 hashes |

## How it works inside

### The path of a frame

```
Game (Xbox Series)
   │  Xbox graphics commands (the console's D3D12)
   ▼
larp            translates the Xbox executable, system and shaders for the PC
(Scenova-Larp.exe)
   │  PC D3D12
   ▼
vkd3d-proton    turns D3D12 into Vulkan (d3d12.dll + d3d12core.dll in bin\)
   │  Vulkan
   ▼
AMD driver  →  RX 580
```

DXVK's `dxgi.dll` handles the window and frame presentation, together with vkd3d-proton.

### Why go through Vulkan

In native D3D12, the AMD driver doesn't give the RX 580 several features larp requires: *enhanced barriers*, `SV_Barycentrics`, *mesh shaders* and *shader model* 6.6. In **Vulkan**, the same driver exposes a good part of them (barycentrics, synchronization 2, descriptor buffer). vkd3d-proton builds D3D12 on top of Vulkan and covers the gap.

vkd3d-proton 3.2 expects extensions the RX 580's driver doesn't have (`VK_KHR_maintenance5` and `maintenance6`). This package's changes make vkd3d-proton work without them. They also add a second attempt: when the driver refuses a *pipeline* because of the way some constant data (CBVs) is read, vkd3d-proton tries again reading that data as a *storage buffer*, which the driver accepts.

### What larp had to change

- **Emulated mesh shaders.** The game draws characters, buildings and much of the world with *mesh shaders*, which the RX 580 doesn't have. larp turns each *mesh shader* into a *compute* program that writes the triangles to a buffer, and then into a *vertex shader* that reads that buffer and draws. To cost less, it batches several of these draws together, with a single barrier between the compute part and the drawing part. Indirect draws (whose count the card only learns at run time) are converted too.
- **Wave32 programs on wave64.** The console's shaders run in groups of 32 threads (*wave32*). The RX 580 only has groups of 64 (*wave64*). larp runs those programs "padded" and makes each half of a 64-wide group behave like a 32-wide group.
- **No ray tracing.** The card has no ray tracing. The game's rays are treated as if they hit nothing, passes that only serve ray tracing are skipped, and indirect light is replaced by an approximation (ambient light). Exposure was tuned so the picture isn't too dark.
- **Limits for the card.** Caps on very long indirect draws (which could hang the card), a short wait for *pipelines* that aren't ready yet (the frame goes on without them instead of freezing), and a time limit on how long the menu waits for shaders to build.

### What the launcher does when you click Jogar

1. Checks that `bin\Scenova-Larp.exe` exists and that the game is still in the chosen folder.
2. On the first run, creates `data\7952987A\settings.ini` with the light settings.
3. Sets up larp's environment for the RX 580: cache and data folders, fps, FSR, *shader model* 6.6, the limits above and the logs in `logs\`. `LARP_*`, `VKD3D_*` and `DXVK_*` variables already set on your PC are ignored, so they don't interfere.
4. Runs `bin\Scenova-Larp.exe run "<game folder>\game_scarlett_master.exe" --execute --console series-s -- -skipToIIS` (or `series-x`), with no console window, its output going to `logs\play.log`.
5. Stays minimized waiting for the game to close. Then it reads the log and shows the result: all good, the card hung (*device removed*), or another error.

The launcher changes nothing in Windows, installs nothing and doesn't touch the game's folder.

## FAQ

**My antivirus deleted or blocked a file.**
larp reads and translates another executable, and some antivirus programs are suspicious of that. Restore the file and add the package folder to your antivirus exclusions.

**Does it work on my RX 570/590/5700?**
It was only tested on the RX 580 8 GB. Other 8 GB Polaris cards have a good chance of working. Newer cards (RDNA) are better served by the official larp or other ports.

**Can I use the PC version of the game?**
No. larp runs the Xbox Series version, build 1.0.2.1.

**Where are my saves?**
In the package's `data\` folder. Keep that folder before deleting or switching versions.

**Will a new version erase my progress?**
Not if you copy the `data\` folder to the new one. You can copy the `cache\` folder too, but larp may rebuild part of it when the code changes.

## Licenses and source code

| Part | License | Source |
|---|---|---|
| larp with the RX 580 changes (`Scenova-Larp.exe`) | GPL-3.0-or-later | [larpcity/larp](https://github.com/larpcity/larp), commit `1c9c236d` + `codigo\larp-rx580.patch` |
| vkd3d-proton 3.2, modified | LGPL-2.1-or-later | [HansKristian-Work/vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton), tag `v3.2` + `codigo\vkd3d-proton-rx580.patch` |
| DXVK 2.6.2 (`dxgi.dll`) | zlib | [doitsujin/dxvk](https://github.com/doitsujin/dxvk), unmodified |
| AMD FidelityFX SDK (`fsr` folder) | MIT | |
| Microsoft Agility SDK (`D3D12` folder) and Visual C++ runtime | Microsoft licenses | |
| `LMScenova-Larp.exe` launcher | GPL-3.0-or-later | `codigo\lancador\` |

The license texts are in the zip's `licencas` folder. `codigo\FONTE.txt` explains how to rebuild each part.

This project is not affiliated with LarpCity, AMD or the game's publisher. All trademarks belong to their owners.
