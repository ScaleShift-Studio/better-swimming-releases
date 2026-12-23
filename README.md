# BetterSwimming releases
This repository has the release files of two things. It has no source code.

- **BetterSwimming** is a Fabric mod for Minecraft 26.2 that makes swimming and being underwater pleasant, on the principles of swimming in Subnautica. Swimming is faster, air and drowning work as in Subnautica, held lanterns need fuel, and newly generated oceans are deeper.
- **The BSL Better Swimming patcher** is a program that makes the BSL Better Swimming shader from your own copy of BSL 10.1.1, by Capt Tatsu. BSL is a general shader for the whole game, with real-time shadows, volumetric light, ambient occlusion, bloom, and customizable clouds and water. The patch changes how BSL draws water, to go with the mod: it adds ocean waves, Snell's window, underwater caustics, and pitch black ocean depths. This repository does not have the shader, and it does not have BSL. At Capt Tatsu's request, the changes are distributed only as a patch, so you download BSL separately, from [BSL's page on Modrinth](https://modrinth.com/shader/bsl-shaders), and the patcher makes the shader on your computer.

The mod and the shader patcher have separate releases here, each tagged by name and version. Each shader release names the BetterSwimming version it matches.

## Requirements
For the mod:
- Minecraft 26.2
- Fabric Loader 0.20.0 or newer
- Fabric API
- Java 25, which the Modrinth App and Prism Launcher install themselves

For the shader:
- Iris
- The official `BSL_v10.1.1.zip`, from [BSL's page on Modrinth](https://modrinth.com/shader/bsl-shaders)
- A GPU that supports custom images, compute shaders, and tessellation

## Installing the mod
The mod goes on the server and on each player's computer.

1. Install Fabric for Minecraft 26.2.
2. Download `betterswimming-<version>.jar` from the mod's latest release.
3. Put it in the `mods` folder, along with Fabric API.

The jar includes the BetterSwimming 3D Lanterns resource pack, which is on by default. You can turn it off in `Options > Resource Packs`.

## Installing the shader
This repository has the patcher, not the shader. At Capt Tatsu's request, BSL itself is only downloaded from its official page, so you download it yourself, and the patcher makes `BSL Better Swimming.zip` from it.

Download the patcher for your system from the shader's latest release:

| System | File |
| --- | --- |
| Windows | `bslBetterSwimmingPatcher-windows.exe` |
| Linux | `bslBetterSwimmingPatcher-linux` |

The patcher is unsigned, so your system may warn you before it runs.

First, on every system:
1. Install Iris.
2. Download BSL 10.1.1 from [BSL's page on Modrinth](https://modrinth.com/shader/bsl-shaders) into your `minecraft/shaderpacks` folder. Keep the name `BSL_v10.1.1.zip`, and don't unzip it.
3. Put the patcher in the same folder.

### Windows
4. Double-click the patcher. If Windows warns that it is from an unknown publisher, click **More info**, then **Run anyway**.
5. When it says it is done, press `Enter` to close it.

### Linux
4. Open a terminal in the `shaderpacks` folder and run:
```sh
chmod +x bslBetterSwimmingPatcher-linux
./bslBetterSwimmingPatcher-linux
```

### Then, on every system
The patcher writes `BSL Better Swimming.zip` beside the BSL zip, and does not change the original. In the game, select it under `Options > Video Settings > Shader Packs`.

Waves, caustics, and the mirror on the water's surface seen from below need Realtime Shadows, which is on by default.

## Checking a download
Each release has a `SHA512SUMS` file. Download it into the same folder as your file.

On Linux:
```sh
sha512sum --ignore-missing -c SHA512SUMS
```

On Windows, in PowerShell, with the name of the file you downloaded, then compare the result with that file's line in `SHA512SUMS` (capital and lowercase letters don't matter):
```powershell
(Get-FileHash -Algorithm SHA512 bslBetterSwimmingPatcher-windows.exe).Hash
```

## Licence and credits
BetterSwimming, the mod, is under the MIT licence, Copyright (c) 2026 ScaleShift.

The BetterSwimming 3D Lanterns resource pack, inside the mod's jar, uses Vanilla Tweaks' 3D lantern item model, from their 3D Chains pack, created by Stridey. The model is their file, unchanged. The pack adds to it: it gives that model to the unlit lanterns the mod adds, as well as to the game's own lanterns. This follows [Vanilla Tweaks' terms](https://vanillatweaks.net/terms), which allow their work inside another project when the project is free, credits them, and adds to their work instead of redistributing it unchanged. As the terms ask, the jar and the pack each have a `credits.txt` with this line:

Credits: Vanilla Tweaks: https://vanillatweaks.net/

BSL Better Swimming is made from [BSL](https://modrinth.com/shader/bsl-shaders), by Capt Tatsu. At the time of writing, BSL is all rights reserved (and therefore this shader inherits that licence). The licence holder, Capt Tatsu, has given me express permission to redistribute this modification of BSL as a patch. You may not redistribute this shader in its entirety - only direct people to BSL's official download while also distributing this patch.
