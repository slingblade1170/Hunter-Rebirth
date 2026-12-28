# Hunter: The Reckoning Rebirth

**Windows x64 · 5.1 Preview + Direct Play 4.7 · 1–4 hunters · Solo, couch, LAN and internet co-op**

[Download the Windows launcher](https://github.com/slingblade1170/Hunter-Rebirth/releases/download/v5.1-preview/Hunter-Rebirth-5.1-Portable-Windows-x64.zip) · [Install](#install) · [Play with friends](#play-with-friends) · [Cheats and New Game+](#cheats-and-new-game) · [Changelog](CHANGELOG.md) · [Report a bug](https://github.com/slingblade1170/Hunter-Rebirth/issues)

Return to Ashcroft alone or with friends. Rebirth builds the game on your Windows PC from your own unmodified **US original Xbox** copy of *Hunter: The Reckoning*. Optional AI hunters can fill the party. The launcher builds two versions from the same disc.

| Choose | Best for | Profile beside the launcher |
| --- | --- | --- |
| **Play 5.1 Preview** | Try native co-op, cheats, New Game+ or level select. Stream, local play and solo are available too. | `Sandbox Player` |
| **Play 4.7** | Continue an existing 4.7 campaign, play locally or stream the host’s game to your group. | `Player` |

**Already have a save?** [Back it up and copy it over](#portable-saves-and-upgrades) before first play. Native co-op currently starts a **New Game**. To continue a saved game online, use **Stream** in the version that owns the save.

## What’s new in 5.1

- Each PC in **Native** co-op runs the game and renders its own graphics. The host controls party settings. F3 shows connection and simulation stats.
- **22 cheat and campaign options** include infinite ammo, God mode, speed controls, slow motion, instant revival, all weapons and all powers. All start off. Only the host can change them during a network game.
- **New Game+** carries progression into a new campaign against tougher enemies. **Starting level** lets you jump straight to any of 30 maps.
- A combat fix addresses disconnects when two PCs disagree about an enemy’s death. The [full changelog](CHANGELOG.md) also covers earlier improvements to shared lives, AI, the camera, scenery and cinematics.

## Install

1. Check the [Windows requirements](#system-requirements) below. You need Microsoft’s C++ build tools to create the game from your disc.
2. Download [Hunter-Rebirth-5.1-Portable-Windows-x64.zip](https://github.com/slingblade1170/Hunter-Rebirth/releases/download/v5.1-preview/Hunter-Rebirth-5.1-Portable-Windows-x64.zip) from the [5.1 release](https://github.com/slingblade1170/Hunter-Rebirth/releases/tag/v5.1-preview). This is the only release file players need. GitHub’s automatic source archives do not include the launcher.
3. Extract the outer ZIP into a fresh writable folder such as `D:\Rebirth`. Keep **Builder.zip** compressed beside **Hunter-Rebirth.exe**, **Licenses** and **Rebirth-Guide.txt**. Leave the old installation intact during an upgrade.
4. Run **Hunter-Rebirth.exe**. Select **Choose disc image** for an uncompressed ISO or XISO, or **Choose game folder** for an extracted disc. Pick the folder that directly contains `default.xbe`, `scratchimg.bin` and `Media`.
5. Keep the source connected while setup verifies your files, translates the game, generates HD packs, applies changes and compiles both versions. The first build can take several minutes. Use **Play 5.1 Preview** or **Play 4.7** when ready.
6. In **Options / PC Settings**, choose graphics, sound, controls and AI preferences. Restart after changing resolution, fullscreen, AI teammates or the first controller’s player assignment. For later sessions, open the same launcher. You can disconnect the ISO once setup finishes.

Other disc regions and *Redeemer* are unsupported. The download includes modified runtime source and build scripts. The original game, a prebuilt copy, external DLSS, ReShade and RenoDX components are excluded.

## System requirements

**Each PC** needs 64-bit Windows 10 or 11, a Direct3D 11 GPU, [.NET Framework 4.8 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net48) or a compatible later 4.x runtime, and the [Visual C++ x64 Redistributable](https://aka.ms/vc14/vc_redist.x64.exe).

**To build or repair** you need at least 12 GB free on the launcher drive, plus room for your disc image and Microsoft’s tools. The builder includes Python and FFmpeg.

1. Run [Microsoft Visual Studio 2022 Build Tools](https://aka.ms/vs/17/release/vs_buildtools.exe). If you have Visual Studio or Build Tools installed, open **Visual Studio Installer** and select **Modify** for that installation.
2. Check **Desktop development with C++**. Under installation details, include the MSVC C++ x64/x86 tools and a Windows 10 or 11 SDK. [Microsoft’s setup guide](https://learn.microsoft.com/en-us/cpp/build/vscpp-step-0-installation?view=msvc-170) shows the workload screen.
3. Install the selected components. Restart Windows if prompted, reopen **Hunter-Rebirth.exe**, and retry the build. The Visual C++ Redistributable alone cannot compile the game.

These hardware estimates target local play without external graphics add-ons. Choose one CPU and one GPU per column. Stream hosting also needs video encoding capacity and upload bandwidth. Actual performance varies by map, hardware and network.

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

## Play with friends

For solo and couch co-op, start from the ordinary game menu. For network play, each PC needs its own working installation. Use **the same version and mode** across the group. Network games support one player per PC, with up to four hunters. No dedicated server, public lobby or additional streaming program is required.

1. Set graphics on each PC before connecting. For a first Native test, try the 60 FPS limit.
2. At the main menu press **F1**, Xbox **Y** or PlayStation **Triangle**. In 5.1, use left or right on the co-op home screen to switch between **Native / Preview** and **Stream / Co-op**. Direct Play 4.7 uses the host’s stream.
3. Connect over [LAN](#on-the-same-home-network) or the [internet](#over-the-internet). Wait for all players to join before starting.

| Mode | What each player sees | Session rules |
| --- | --- | --- |
| **Native** in 5.1 | Each PC runs the simulation and renders graphics and audio locally. | **New Game** only. No joining in progress, save transfer, Quick Resume or F7/F12 rescue. A lost player or sustained mismatch ends the session. |
| **Stream** in 5.1 or 4.7 | Guests receive the host’s picture and audio and send controls back. | The host chooses New Game, Continue or Quick Resume and keeps the save. Rescue keys work on the host. Dropped seats have a two-minute recovery window. |

### On the same home network

The host chooses **Host a home game**. Guests choose **Find a home game** and select the host. If discovery fails, the host can select **Copy LAN invite** and send it privately. Guests copy the invitation and choose **Paste invite**. Avoid isolated guest Wi-Fi. LAN needs no internet lookup or router forwarding.

### Over the internet

1. The host selects **Host over internet → Automatic setup**. The game asks ipify for the public IPv4 address and tries to open a temporary UDP mapping with UPnP or NAT-PMP.
2. Select **Copy internet invite** and send the complete `HR4/` invitation privately. It contains your address, port and party key. Keep it off streams, screenshots, logs and public posts.
3. Guests copy the entire invitation and choose **Paste invite**. The host waits in the party screen.

### Start the session

Guests choose **Ready up**. Once everyone is present, the host selects **Start session**, then **New Game** for Native. In Stream the host can also continue a campaign. At character selection, guests join and pick their hunter with **A**, **Cross** or the Use key (default **E**). The host handles story prompts.

### Connection and picture quality

- **Connection closed** — Confirm the host is still in the party screen. Use a new invite after reopening a room. **Host over internet → Check connection** runs a check without asking for a port mapping. A successful remote join confirms reachability.
- **Check forwarding** — Allow the built game through Windows Firewall on the relevant network. If automatic setup fails, the host can manually forward **UDP 37240** to the host PC, copy their public IPv4 address and choose **Use copied public IPv4**. Keep the firewall enabled. Carrier-grade NAT or a second router can prevent inbound connections. Try another host with a reachable public IPv4. There is no relay fallback.
- **Native lag or disconnect** — Press **F3** to see simulation rate, round-trip time, queued ticks and bandwidth. A slow PC or level load can hold up the party. If a guest leaves or the session ends, restart all copies and create a new party. If this repeats, try Stream.
- **Choppy Stream video** — Before hosting, try **Stream settings → 720p**, **Auto H.264** and **Adaptive bitrate**. Ethernet helps. 1080p and 1440p are available. Classic JPEG uses more bandwidth. The host’s upload is shared across guests.
- **Stream reconnect** — Leave the game open for automatic recovery. AI can cover a dropped seat for two minutes. If the guest game crashed, relaunch on the same PC and Windows profile and paste the same invite before the timeout. Leaving deliberately releases the seat.
- **End a session** — Guests can leave with **F1** or **Start + Back**. The host returns to the main menu and selects **F1 → Close party**. The game asks the router to remove temporary mappings. Remove any manual forwarding when you finish.

## Cheats and New Game+

Choose **Play 5.1 Preview**. At the title or while paused, press **F2**, Xbox **X**, PlayStation **Square** or Switch **Y**. You can also use **PC Settings → Cheats / New Game+**. F2 still opens Wardrobe during character selection.

Use the arrows or D-pad to choose a section. Press Enter or the bottom face button to select. Left and right adjust values. Esc or the right face button goes back. Press the opening shortcut again to close. In network games, the host controls these settings for the whole party.

| Section | Options |
| --- | --- |
| **Hunters** | God mode, infinite Conviction, unlimited shared lives, instant revival, movement speed and attack speed from 100% to 200% |
| **Arsenal** | Infinite ammo, rapid fire, unlimited durability for the chainsaw, all weapons, all powers, max XP and stats, one-hit kills |
| **World** | Freeze enemies, stop enemy spawns, enemy health from 50% to 400%, super knockback, big heads, slow motion, regroup at host |
| **Campaign** | Starting level or New Game+ |

**Before starting a new run**, open **Cheats → Campaign** at the title. Choose one option, close the menu and select **New Game**.

- **Starting level** jumps to any of 30 maps. It skips earlier events and their rewards. Choose **Default** for the full opening.
- **New Game+** reads the newest eligible save with earned XP at launch and carries over each played hunter’s XP, rank and Edge awards. Enemies have at least double health. You don’t need to beat the campaign first. Check the source level shown in the menu and restart the preview to refresh it.

Every launch starts with cheats off. **Disable all cheats** turns off the switches and resets multipliers. Granted XP, powers and items can stay in your current run and sandbox saves. For a fresh unmodified run, disable everything and start a new game.

**Turn off Freeze enemies and Stop enemy spawns before required fights or escorts.** They can prevent objectives from advancing. God mode covers combat damage, and objectives can still fail. Instant revival needs a surviving teammate. Regroup at host brings living teammates to a living host on the next gameplay update.

## Portable saves and upgrades

**From 4.7, 3.5 or RC3** — Build both versions from your original disc in a fresh folder. Close both games and launchers. Back up your old `Player` folder, then copy it beside the new **Hunter-Rebirth.exe** before first play. Leave the old `Runtime` folder behind. Choose **Play 4.7** to check your saves before retiring the old installation.

**From RC2** — Copy the contents of `%LOCALAPPDATA%\Hunter Rebirth\local-player` into `Player` beside the new launcher. Check that `Player\hdd` exists without an extra folder in between. The original installation stays in place.

| Folder beside the launcher | Contents |
| --- | --- |
| `Runtime` | Installed game files, generated HD packs, build records and setup log |
| `Player` | Direct Play 4.7 saves, settings, controls, virtual Xbox storage and logs |
| `Sandbox Player` | Separate 5.1 Preview saves, settings, controls, virtual Xbox storage and logs |

On the launcher, **4.7 saves** and **5.1 preview saves** open the matching folders. **Guide & controls** opens the offline setup and controls guide.

**Back up both profiles first** if the destination has existing progress. Profiles do not merge automatically. New Game+ reads earned progression without overwriting the original save. If you’ve played both versions, the latest eligible save can come from either profile.

To move your own installation to another drive or PC, close the game and launcher and copy the entire folder. Run **Hunter-Rebirth.exe** and choose **Verify files**. The destination still needs the Windows runtime prerequisites. Once built, you can play without the ISO or compiler. Use NTFS or exFAT and keep the drive connected during play. Share only the clean release ZIP.

## Quick controls

| Action | Default input |
| --- | --- |
| Co-op menu | F1, Xbox Y or PlayStation Triangle at the main menu |
| Cheats in 5.1 | F2, Xbox X, PlayStation Square or Switch Y at the title or pause menu |
| Wardrobe | F2 at character select, up/down to choose a hunter, left/right to preview outfits |
| Regroup living AI | V or left-stick click during gameplay |
| Host rescue point in local play or Stream | F7 to mark, F12 to restore |
| Network stats | F3 during a session |
| Weapon and Edge wheel | Hold RB, R1 or R, aim with the right stick, then release. On keyboard hold G, tap arrows and release G. |
| Keyboard for player 1 and pad for player 2 | In PC Settings open Controls / Weapon wheel → Remap keyboard / mouse. Assign the first pad to Player 2, back out and relaunch. |
| AI report | F8 during play to save up to 12 seconds of recent AI activity |

## Host checkpoints

In local play or Stream, press **F7** on the host when everyone is alive on solid ground. Look for **Party saved**. Press **F12** during play to restore positions, health, Conviction and shared lives. Leave both keys free of custom bindings. These keys are unavailable in Native.

The mark lasts until you close the game or replace it. Objectives, enemies, keys, XP and pickups keep their current state. A locked boss fight keeps the party inside the arena. If a failed objective sends you back to the main menu, keep the host game open and reload the same level with the same hunters and human player count. Repeat required triggers, collect keys and press **F12** when everyone is alive. A reload uses the newly loaded equipment.

## What changed in Rebirth

### Co-op and AI partners

- Up to four hunters share the screen with separate local inputs and an optional shared camera. Open Co-op from the main menu for LAN and private internet play.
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

## Earlier changes in Direct Play 3.5

- **Direct Play** adds built-in LAN discovery and private internet invites. One host runs the campaign and shares video and audio. Guests send controls. Couch co-op and solo play still work offline.
- **Connection tools** add automatic IPv4 lookup and temporary router forwarding, a manual option, diagnostics, two-minute seat recovery, adaptive H.264 and F3 network stats.
- **Regroup** calls living AI teammates to your hunter. Tap **V** or click the **left stick**. A call briefly interrupts rescues. Teammates react faster, protect nearby players and switch targets when blocked.
- **Respawn fixes** let a returning hunter regroup before everyone is back. Connected guests keep their seats while down. AI rescuers avoid picking up dropped equipment, and equipment checks prevent a returning hunter from using another hunter’s gear.
- **Minimum 3 lives** is on by default under **PC Settings**. Loading a save or starting a level raises the shared pool to three if needed. Earned lives above three stay intact. Deaths still cost lives. Switch it off for the original rules at the next load or level start. The host controls this setting.
- **Ultrawide and camera** add automatic aspect detection up to 32:9, manual aspect options and Original, Wide (default) and Far camera views. Guest streams stay 16:9. Texture cache moved to **Graphics / FPS**.
- **Subtitles and menus** retime the opening narration and campaign dialogue cues across nine campaign files. **Quit Game** now exits to desktop from the main menu.

## Testing and recovery

The final paired opening test ran two game instances on one PC. Both recorded a median 60 FPS at 1080p, with two samples below 55 FPS. All four hunters matched across 467 sampled positions after correction. Tests also recorded brief state differences and earlier stalls with screen capture enabled. Native is experimental. A full campaign and separate-household test on this build remain unverified.

For setup errors check `Runtime\build.log` and [the required components](#system-requirements). Keep the path short and writable. Choose **Verify files** after a transfer. Repair requires your original disc data.

For [bug reports](https://github.com/slingblade1170/Hunter-Rebirth/issues), include the version, mode, level, nearest landmark, enabled cheats and what happened on each PC. Save the relevant logs from `Player\logs` or `Sandbox Player\logs` before launching again. Remove personal paths, addresses and invitations. Never attach the game image, installation folder or player profiles.

## Runtime source and credits

Built by **Slingblade1170** using DirectXbox. This is an unofficial fan project. Keep disc images, installed game files, saves and personal logs out of the repository.

Developers can download [Hunter-Rebirth-5.1-Runtime-Source.zip](https://github.com/slingblade1170/Hunter-Rebirth/releases/download/v5.1-preview/Hunter-Rebirth-5.1-Runtime-Source.zip) for the base DirectXbox engine source, build instructions and third-party notices. Rebirth’s changes and build scripts are in the Windows download’s `Builder.zip`. DirectXbox is distributed under GPL-3.0. Third-party components have their own licenses. See **Licenses** in the download.

The builder uses Gyan’s FFmpeg 9.0.2 full Windows build for local texture processing. See [FFmpeg source at the build’s recorded revision](https://github.com/FFmpeg/FFmpeg/tree/946fcce07b), [Gyan’s build information](https://www.gyan.dev/ffmpeg/builds/) and `FFmpeg-build-info.txt` in the runtime source archive.
