# Hunter: The Reckoning Rebirth

**Windows x64 · Portable RC3 prerelease · 1–4 players · Local co-op**

Rebirth turns a clean US Xbox copy of *Hunter: The Reckoning* into a Windows game on your own PC. Fight through Ashcroft with friends on one screen, fill empty seats with AI hunters, or mix the two. The launcher leaves your original disc image unchanged.

[Download RC3 from Releases](https://github.com/slingblade1170/Hunter-Rebirth/releases/tag/rc3) · [Controls and setup guide](Rebirth-Guide.txt) · [Report a bug](https://github.com/slingblade1170/Hunter-Rebirth/issues)

![Rebirth launcher showing the disc image and game folder options](Launcher.png)

## System requirements

**RC3 hardware estimates** · We haven't benchmarked these configurations yet. Resolution and frame rate are targets for the standard release without external DLSS 5 mods.

| Component | Estimated minimum | Recommended | Recommended for 4K |
| --- | --- | --- | --- |
| Display target | 720p–1080p | 1080p–1440p at 60 FPS | 2160p (4K) |
| Windows | 10 x64 | 11 x64 | 11 x64 |
| Intel CPU | Core i5-6500 | Core i5-10400 | Core i5-12400 |
| AMD CPU | Ryzen 3 1200 | Ryzen 5 3600 | Ryzen 5 5600 |
| RAM | 8 GB | 16 GB | 16 GB |
| NVIDIA GPU | GTX 1050 Ti | GTX 1660 Super | RTX 3060 |
| AMD GPU | RX 570 | RX 5600 XT | RX 6600 XT |
| VRAM | 4 GB | 6 GB | — |
| Free space | 12 GB | 20 GB on SSD | 20 GB on SSD |

For each target, choose either CPU and either GPU.

- **To play**, use Windows 10 or 11 x64 with a Direct3D 11 GPU, .NET Framework 4.8 and the Visual C++ x64 Redistributable.
- **To build or repair**, allow at least 12 GB free on the launcher drive. Install Microsoft Visual Studio Build Tools with **Desktop development with C++**, MSVC x64 and a Windows 10 or 11 SDK. The builder includes Python and FFmpeg.

## Install

1. Download **Hunter-Rebirth-RC3-Portable-Windows-x64.zip** from the RC3 release. GitHub's automatic archives contain only the repository documentation and screenshots.
2. Extract the outer ZIP into a short, writable folder such as D:\Rebirth. Leave **Builder.zip** compressed beside **Hunter-Rebirth.exe**, **Licenses** and **Rebirth-Guide.txt**.
3. Run **Hunter-Rebirth.exe**. Select **Choose disc image** for an uncompressed ISO or XISO. For an extracted disc, choose the folder containing `default.xbe`, `scratchimg.bin` and `Media`.
4. Keep the source connected while the launcher verifies the files, translates the game, generates the HD packs, applies the patches and compiles the Windows executable. Allow several minutes for the first build.
5. Click **Play Rebirth**. On future launches, use the same launcher. The disc image can be disconnected after setup.

Use an unmodified **US original Xbox** copy of *Hunter: The Reckoning*. Other regions and *Redeemer* are unsupported. The release includes modified runtime source and build scripts. The original game, the compiled game and external DLSS 5, ReShade and RenoDX components are excluded.

## What's new in Portable RC3

The launcher stores the game in **Runtime** and your profile in **Player**, both beside **Hunter-Rebirth.exe**. This includes saves, settings, outfits, bindings, virtual Xbox storage, checkpoints, logs and reports. The installer checks free space on the destination drive.

**To switch PCs or drives**, close the game and launcher, copy the entire folder, then run **Hunter-Rebirth.exe** at the destination. Choose **Verify files** to check the copy. Once built, the game needs neither the ISO nor the compiler to play. Each PC still needs the Windows runtime prerequisites above. Use NTFS or exFAT and keep the drive connected during play.

**Upgrading from RC2?** Build in a fresh folder. RC3 leaves your AppData installation untouched. Before the first play, close both launchers and copy the contents of `%LOCALAPPDATA%\Hunter Rebirth\local-player` into `Player` beside the new launcher. Back up existing saves first. Profiles do not merge automatically.

Share the clean release ZIP. Your populated Runtime and Player folders contain game files and personal data.

## What changed in Rebirth

### Co-op and AI partners

- Up to four hunters share the screen with separate local inputs and an optional shared camera. The online lobby and overlay have been removed.
- Optional AI teammates fill open seats. Local players can take over those hunters.
- Partners follow the lead hunter around obstacles, spread out in melee and reposition when allies or civilians block a shot.
- Updated targeting, attack timing, Edge use, shockwave reactions and regrouping. A second teammate can take over a revive if the first gets stuck.

### HUD, controls and equipment

- Redesigned health and power bars, equipment icons, ammo counts and directional hit indicators.
- A compact weapon and Edge wheel sits beside each hunter’s HUD. It filters selections by inventory and ammunition so uncollected equipment stays out of the wheel.
- Selecting an Edge requests a cast. Melee-only powers such as Smite switch the hunter back to melee before casting. Normal costs and restrictions apply.
- Configurable keyboard and mouse bindings, selectable wheel shoulder, device-specific prompts and a wheel reference in PC Settings.

![Four hunters in Subway with the updated corner HUD](Subway.png)

### Graphics, performance and outfits

- Original Xbox and Enhanced presets. Choose 480p at 4:3 or widescreen 720p, 1080p, 1440p and 2160p.
- Windowed or fullscreen display, up to 16× anisotropic filtering, optional FXAA, FPS counter and Native, 30, 60, 120 or Uncapped frame settings.
- Original, HD and HD + materials texture modes, optional character highlights and a combat texture cache. Updated hunters, enemies, bosses, permanent equipment and temporary pickups.
- Wardrobe previews at character select. The Avenger, Judge and Martyr have seven looks each. The Defender has eight, including Velvet Vice. Counts include default outfits.
- New loading artwork, improved menu spacing, widescreen interface, PC Settings pages, taskbar icon and Quick Resume checkpoint lookup.

### Campaign and cinematics

- More surface detail, lighting and environmental props, including street litter, vegetation and grave markers. Added detail to industrial, prison, hospital and mansion areas.
- Repaired malformed scenery in City Streets, Playground, Graveyard and all three Mansion exterior maps, including the dumpster in the alley before the prison.
- Revised cinematic materials and two Death Row close-ups across the four hunter variants.

### Audio

- Live 0–150% controls for music, dialogue, ambience, effects and enemies, footsteps, reloads, swings and gunfire. Optional Night mix.
- Restored two missing Meat footstep samples in Meal Hall and a Teddy sound in Church from disc data.

## Quick controls

| Action | Input |
| --- | --- |
| Weapon and Edge wheel | Hold RB, R1 or R, aim with the right stick, then release. On keyboard, hold G, tap arrows and release G. |
| Wardrobe | Press F2 at character select. Use up/down to choose a hunter and left/right to preview outfits. |
| Keyboard for player 1 and pad for player 2 | In PC Settings, open Controls / Weapon wheel → Remap keyboard / mouse. Set the first pad to Player 2, back out and relaunch. |
| AI report | Press F8 during play to save up to 12 seconds of recent AI activity. |

## Testing and recovery

Use **Verify files** after a transfer and **Open player folder** to find saves, preferences, logs and reports. Setup failures are logged in `Runtime\build.log`. For visual issues, include the map, nearest landmark, graphics settings and a screenshot. Review logs for personal paths before sharing them.

Built by **Slingblade1170** using DirectXbox. Third-party notices are in the download's **Licenses** folder.

## Runtime source and credits

The [RC3 release](https://github.com/slingblade1170/Hunter-Rebirth/releases/tag/rc3) includes **Hunter-Rebirth-RC3-Runtime-Source.zip** for developers. It contains the DirectXbox engine source, build instructions and third-party notices. Rebirth-specific runtime changes and build scripts are in the Windows download's `Builder.zip`. DirectXbox is distributed under GPL-3.0, with individual third-party components under their own licenses.

The builder uses Gyan's FFmpeg 9.0.2 full Windows build for local texture processing. [FFmpeg source at the build's recorded revision](https://github.com/FFmpeg/FFmpeg/tree/946fcce07b) and [Gyan's build information](https://www.gyan.dev/ffmpeg/builds/) are available separately. See `FFmpeg-build-info.txt` in the runtime source archive for configuration details.

This is an unofficial fan project. Keep your disc image, installed game files, saves and personal logs out of this repository.
