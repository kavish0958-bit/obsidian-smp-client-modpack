# Obsidian SMP — client setup for friends

**Public GitHub repository:** https://github.com/kavish0958-bit/obsidian-smp-client-modpack

This repository is a client-side Java Fabric setup guide and exact mod manifest. It contains no mod JARs, server plugins, world data, account files, passwords, or launcher settings. The GitHub **Code → Download ZIP** download is only this guide and manifest. Download actual mods and the shader pack from the official Modrinth, CurseForge, or developer links listed below and in `client-mods.json`.

## Exact profile target

- Minecraft Java: **26.3 only** (do not update to 26.4)
- Fabric Loader: **0.20.1**
- Java: **25** (only if the launcher needs a runtime; don't uninstall or replace another Java)
- Launcher: TLauncher, using a separate profile named something like `Obsidian SMP Fabric 26.3`
- Shader pack: **BSS Shader v1.0** (select it in Iris when wanted; shaders can be turned off in-game)

## Client mods in the verified working profile

| Mod | Exact installed version | Purpose / source |
|---|---|---|
| Fabric API | 0.169.0+26.3 | Fabric mod dependency — [Modrinth version](https://modrinth.com/mod/fabric-api/version/nhe4QKNC) |
| Fabric Language Kotlin | 1.14.4+kotlin.2.5.0 | Zoomify dependency — [Modrinth version](https://modrinth.com/mod/fabric-language-kotlin/version/5gm6MHc3) |
| Durability Tooltip | 1.2.0+a (file: 1.2.0a) | Durability on inventory hover — [developer GitHub](https://github.com/SuperMartijn642/DurabilityTooltip) / [CurseForge project](https://www.curseforge.com/minecraft/mc-mods/durability-tooltip) |
| SuperMartijn642's Config Lib | 1.1.8a | Durability Tooltip dependency — [Modrinth version](https://modrinth.com/mod/supermartijn642s-config-lib/version/eYcALOr1) |
| Iris | 1.12.3+26.3 | Shader menu and shader loading — [Modrinth version](https://modrinth.com/mod/iris/version/fvZhQOqk) |
| Sodium | 0.9.3+26.3 | Iris-required rendering dependency — [Modrinth version](https://modrinth.com/mod/sodium/version/tFcTKXDx) |
| BSS Shader | 1.0.0 (pack v1.0) | Lightweight shader pack — [Modrinth project](https://modrinth.com/shader/bss-shader) |
| LambDynamicLights | 4.13.1+26.3 | Dynamic held-light, including offhand torch — [Modrinth version](https://modrinth.com/mod/lambdynamiclights/version/psn1Sf1S) |
| Simple Voice Chat | 2.6.27+26.3 | Voice chat client — [Modrinth version](https://modrinth.com/plugin/simple-voice-chat/version/x9jLR94Q) |
| YetAnotherConfigLib (YACL) | 3.9.12+26.3 | Zoomify dependency — [Modrinth version](https://modrinth.com/mod/yacl/version/GAdyZJj9) |
| Zoomify | 2.16.3+26.3 | Zoom key feature — [Modrinth version](https://modrinth.com/mod/zoomify/version/bvz5KJLQ) |

These versions were read from the owner's working profile files. Before downloading, confirm the exact file still lists Minecraft 26.3 and Fabric on its official source. If an exact release is unavailable or compatibility cannot be verified, stop and ask; do not substitute Minecraft 26.4, a random mod build, or another loader.

## How friends should use this

1. Open this public repository link: https://github.com/kavish0958-bit/obsidian-smp-client-modpack
2. Give the link to your AI assistant and separately provide the owner's install prompt (shared outside this repository). Tell the AI to read `README.md` and `client-mods.json` first.
3. Create a separate TLauncher Fabric profile for Minecraft 26.3 / Fabric Loader 0.20.1. Keep existing profiles and worlds.
4. Download only the exact client files from their official source links. Put Fabric mods in the new profile's own `mods` folder and BSS Shader in its own `shaderpacks` folder.
5. Launch to the main menu and check the mod list/log. Hover a damaged tool in inventory; test offhand torch lighting in a dark area; open Iris settings to check the shader menu and toggle.
6. Join OBSIDIAN SMP. The server offers its resource pack when joining; this repository does not include or change it.

## Do not copy from the owner's computer

Do not share/copy the entire `.minecraft` or TLauncher profile. It includes personal settings, server list, resource-pack cache, worlds, and launcher-specific configuration. Do not put `servers.dat`, saves, `options.txt`, `TLauncherAdditional.json`, server address/credentials, plugin files, or any password/token into a shared repository.

## Server-only / excluded

This is a **client-only** guide. Server plugins such as AuthMe, GSit, SkinsRestorer, TLauncherSkins, Geyser/Floodgate, and the server-side Simple Voice Chat plugin are not client mods and are not included. Bedrock players do not install this Java Fabric pack. AuthMe has not been confirmed by the owner as tested; do not share or assume any temporary password.

## Known limits

- RyoamicLights was not verified for this exact Minecraft/Fabric version. Do not install it. LambDynamicLights is already installed and the owner reports offhand torch lighting works; friends should still test with their own shader/GPU.
- Voice chat requires the server's existing Simple Voice Chat setup and working server voice networking. This repository does not change server settings.
- The owner has not confirmed AuthMe behavior. This repository does not configure or validate server authentication.
