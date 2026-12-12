# Hunter: The Reckoning Rebirth

**Windows x64 · RC2 prerelease · 1–4 players · Local co-op**

Rebirth turns a clean US Xbox copy of *Hunter: The Reckoning* into a Windows game on your own PC. Fight through Ashcroft with friends on one screen, fill empty seats with AI hunters, or mix the two. The launcher leaves your original disc image unchanged.

[Download RC2 from Releases](https://github.com/slingblade1170/Hunter-Rebirth/releases/tag/rc2) · [Controls and setup guide](Rebirth-Guide.txt) · [Report a bug](https://github.com/slingblade1170/Hunter-Rebirth/issues)

![Rebirth launcher showing the disc image and game folder options](Launcher.png)

## Install

1. Download **Hunter-Rebirth-RC2-Windows-x64.zip** from the RC2 release. GitHub's automatic archives contain only the repository documentation and screenshots.
2. Extract the outer ZIP into a local folder. Leave **Builder.zip** compressed beside **Hunter-Rebirth.exe**, **Licenses** and **Rebirth-Guide.txt**.
3. Run **Hunter-Rebirth.exe**. Select **Choose disc image** for an uncompressed ISO or XISO. For an extracted disc, choose the folder containing `default.xbe`, `scratchimg.bin` and `Media`.
4. Keep the source connected while the launcher verifies the files, translates the game, generates the HD packs, applies the patches and compiles the Windows executable. Allow several minutes for the first build.
5. Click **Play Rebirth**. On future launches, use the same launcher. The disc image can be disconnected after setup.

**Requirements** — Windows 10 or 11 x64, a Direct3D 11 GPU, .NET Framework 4.8, the Visual C++ x64 runtime and 12 GB free on the Windows profile drive. Install Microsoft Visual Studio Build Tools with **Desktop development with C++**, MSVC x64 and a Windows 10 or 11 SDK. The builder includes Python and FFmpeg.

Use an unmodified **US original Xbox** copy of *Hunter: The Reckoning*. Other regions and *Redeemer* are unsupported. The release includes modified runtime source and build scripts. The original test build still displays the label **Private RC2**. This is the same build, now available for public testing. The original game, the compiled game and external DLSS 5, ReShade and RenoDX components are excluded.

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

RC2 was built from a test XISO in a fresh Windows profile directory. All 1,553 installed game files passed verification. The graphics and audio packs matched the reference build, and a launch test reached Subway with four hunters. A second-PC install and a full campaign playthrough of this candidate are still pending.

Use **Verify files** to check an installation and **Open player folder** for saves, settings, logs and reports. The portable tester build shares this player profile. Setup failures are logged in `%LOCALAPPDATA%\Hunter Rebirth\RC2\build.log`. For visual bugs, include the map, nearest landmark, graphics settings and a screenshot. Check logs for personal paths before sharing them.

Built by **Slingblade1170** using DirectXbox. Third-party notices are in the download’s **Licenses** folder.

## Runtime source and credits

The [RC2 release](https://github.com/slingblade1170/Hunter-Rebirth/releases/tag/rc2) includes **Hunter-Rebirth-RC2-Runtime-Source.zip** for developers. It contains the DirectXbox engine source, build instructions and third-party notices. Rebirth-specific runtime changes and build scripts are in the Windows download's `Builder.zip`. DirectXbox is distributed under GPL-3.0, with individual third-party components under their own licenses.

The builder uses Gyan's FFmpeg 9.0.2 full Windows build for local texture processing. [FFmpeg source at the build's recorded revision](https://github.com/FFmpeg/FFmpeg/tree/946fcce07b) and [Gyan's build information](https://www.gyan.dev/ffmpeg/builds/) are available separately. See `FFmpeg-build-info.txt` in the runtime source archive for configuration details.

This is an unofficial fan project. Keep your disc image, installed game files, saves and personal logs out of this repository.
