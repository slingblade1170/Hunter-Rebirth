# Hunter: The Reckoning Rebirth

**Windows x64 · Direct Play 4.7 prerelease · 1–4 players · Local, LAN and internet co-op**

[Download the Windows launcher](https://github.com/slingblade1170/Hunter-Rebirth/releases/download/v4.7/Hunter-Rebirth-4.7-Portable-Windows-x64.zip) · [Release notes](https://github.com/slingblade1170/Hunter-Rebirth/releases/tag/v4.7) · [Online setup](#play-with-friends) · [Report a bug](https://github.com/slingblade1170/Hunter-Rebirth/issues)

Rebirth builds *Hunter: The Reckoning* on your Windows PC from your own clean US Xbox disc image or extracted game folder. Take on Ashcroft alone, share a couch, or host a private campaign for friends. Optional AI hunters can fill open seats.

**Coming from 3.5 or RC3?** Use the new launcher to rebuild from your original disc. [Bring your saves across](#portable-saves-and-upgrades) before your first session.

## What’s new in 4.7

- Increased character capacity in Sewers 3 and six other maps to address invisible enemies and hunters returning as floating weapons.
- Reattached missing guns in the final boss scenes and corrected Martyr’s paired pistols.
- Improved guest video recovery after packet loss on LAN and internet sessions.

**Also new since 3.5** — All players can use the shared life pool. AI hunters leave keys for humans, use pickup guns and yield when players move through them. The camera gives the party more room, and the host can mark a rescue point with **F7** and restore with **F12**.

[Read the full changelog](CHANGELOG.md) for all updates since 3.5, including checkpoint limits, character progression, menu upgrades and scenery fixes.

## System requirements

**Hardware estimates for local play** · Hosting adds video encoding and upload traffic. These configurations have not been benchmarked. Resolution and frame rate are targets for the standard release without external DLSS 5 mods.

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

1. Download **Hunter-Rebirth-4.7-Portable-Windows-x64.zip** from the 4.7 release. GitHub's automatic archives contain only the repository documentation and screenshots.
2. Extract the outer ZIP into a short, writable folder such as D:\Rebirth. Leave **Builder.zip** compressed beside **Hunter-Rebirth.exe**, **Licenses** and **Rebirth-Guide.txt**.
3. Run **Hunter-Rebirth.exe**. Select **Choose disc image** for an uncompressed ISO or XISO. For an extracted disc, choose the folder containing `default.xbe`, `scratchimg.bin` and `Media`.
4. Keep the source connected while the launcher verifies the files, translates the game, generates the HD packs, applies the patches and compiles the Windows executable. Allow several minutes for the first build.
5. Click **Play Rebirth**. On future launches, use the same launcher. The disc image can be disconnected after setup.

Use an unmodified **US original Xbox** copy of *Hunter: The Reckoning*. Other regions and *Redeemer* are unsupported. The release includes modified runtime source and build scripts. The original game, the compiled game and external DLSS 5, ReShade and RenoDX components are excluded.

## Play with friends

**Each PC needs its own working 4.7 installation.** The host runs one game, streams the picture and audio to guests, and receives their controls. Everyone sees the same enemies, camera and cutscenes. The host picks the save, handles story prompts and keeps the campaign progress. Online play supports **one player per PC, up to four hunters**. There is no dedicated server, public lobby directory or separate streaming app.

For solo or couch co-op, use the normal main menu. For a network game, open **Co-op** at the main menu with **F1**, **Y** on Xbox or **Triangle** on PlayStation.

### Host over the internet

1. Pick **Host over internet → Automatic setup**. Give the router a few seconds. The game asks ipify for your public IPv4 address and tries to open a temporary UDP port via UPnP or NAT-PMP.
2. Select **Copy internet invite** and send the complete `HR4/` invite privately to your friends. It contains your address, port and party key. Keep it out of streams, screenshots, logs and bug reports.
3. Stay in the party screen until everyone has joined and selected **Ready up**. Starting early locks out new guests.

### Join over the internet

1. Copy the complete invitation, then choose **Co-op → Paste invite**. Select **Ready up**.
2. The host selects **Start session**, then **New Game**, **Continue** or **Quick Resume**. Guests watch while the host handles the menus.
3. At character selection, press **A**, **Cross** or **Use** (default **E**) to join and confirm your hunter. Use the same host next time to continue the campaign.

### Play on a home network

On a trusted network, the host chooses **Host a home game**. Guests choose **Find a home game** and select the host. If discovery fails, try **Copy LAN invite** and **Paste invite**. Ready up and start just as above. LAN play needs no internet lookup or router forwarding. Avoid isolated guest Wi-Fi.

### Connection and picture quality

- **Connection closed** — Make sure the host is still in the lobby. Ask for a new invite if they reopened the party. The host can run **Host over internet → Check connection** without requesting a port mapping. Only a successful remote join confirms reachability.
- **Check forwarding** — Allow the built game through Windows Firewall on the appropriate network. If automatic setup fails, the host can manually forward **UDP 37240** to the host PC, copy their public IPv4 and select **Use copied public IPv4**. Keep the firewall enabled. If the ISP uses carrier-grade NAT or the house has two routers, try hosting from a different connection with reachable public IPv4. There is no relay fallback.
- **Choppy stream** — Before hosting, try **Stream settings → 720p**, **Auto H.264** and **Adaptive bitrate**. Ethernet helps. The host can also choose 1080p or 1440p. Classic JPEG uses more bandwidth. Press **F3** for network stats. The host's upload is shared across guests.
- **Disconnected** — Leave the game open for automatic recovery. A dropped seat is reserved for two minutes and AI can cover it. If the guest game crashed, relaunch on the same PC and Windows profile and paste the same invite before the timeout. Leaving deliberately releases the seat.
- **Finished playing** — Guests can leave with **F1** or **Start + Back**. The host returns to the main menu and selects **F1 → Close party**. The game asks the router to remove temporary mappings. Remove any manual forwarding yourself when you no longer need it.

## Earlier changes in Direct Play 3.5

- **Direct Play** adds built-in LAN discovery and private internet invites. One host runs the campaign and shares video and audio. Guests send controls. Couch co-op and solo play still work offline.
- **Connection tools** add automatic IPv4 lookup and temporary router forwarding, a manual option, diagnostics, two-minute seat recovery, adaptive H.264 and F3 network stats.
- **Regroup** calls living AI teammates to your hunter. Tap **V** or click the **left stick**. A call briefly interrupts rescues. Teammates react faster, protect nearby players and switch targets when blocked.
- **Respawn fixes** let a returning hunter regroup before everyone is back. Connected guests keep their seats while down. AI rescuers avoid picking up dropped equipment, and equipment checks prevent a returning hunter from using another hunter’s gear.
- **Minimum 3 lives** is on by default under **PC Settings**. Loading a save or starting a level raises the shared pool to three if needed. Earned lives above three stay intact. Deaths still cost lives. Switch it off for the original rules at the next load or level start. The host controls this setting.
- **Ultrawide and camera** add automatic aspect detection up to 32:9, manual aspect options and Original, Wide (default) and Far camera views. Guest streams stay 16:9. Texture cache moved to **Graphics / FPS**.
- **Subtitles and menus** retime the opening narration and campaign dialogue cues across nine campaign files. **Quit Game** now exits to desktop from the main menu. The launcher’s **Upgrades & controls** button opens the updated guide.

## Portable saves and upgrades

**From 3.5 or RC3** — Extract 4.7 into a fresh folder and build from your original disc. Close both launchers. Back up your old **Player** folder, then copy it next to the new launcher before playing. Keep the old **Runtime** separate. Back up any progress already in the destination first.

The launcher stores the game in **Runtime** and your profile in **Player**, both beside **Hunter-Rebirth.exe**. This includes saves, settings, outfits, bindings, virtual Xbox storage, checkpoints, logs and reports. The installer checks free space on the destination drive.

**To switch PCs or drives**, close the game and launcher, copy the entire folder, then run **Hunter-Rebirth.exe** at the destination. Choose **Verify files** to check the copy. Once built, the game needs neither the ISO nor the compiler to play. Each PC still needs the Windows runtime prerequisites above. Use NTFS or exFAT and keep the drive connected during play.

**Upgrading from RC2?** Build in a fresh folder. 4.7 leaves your AppData installation untouched. Before the first play, close both launchers and copy the contents of `%LOCALAPPDATA%\Hunter Rebirth\local-player` into `Player` beside the new launcher. Back up existing saves first. Profiles do not merge automatically.

Share the clean release ZIP. Your populated Runtime and Player folders contain game files and personal data.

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

## Host checkpoints

With everyone alive on solid ground, press **F7** in the host game window. Look for **Party saved**. Press **F12** during play to restore positions, health, conviction and shared lives. Leave both keys free of custom bindings. This works in local, LAN and internet games.

The mark lasts until the host closes the game or replaces it. Objectives, enemies, keys, XP and pickups keep their current state. During a locked boss fight the party recovers inside the arena. If an objective failure returns you to the main menu, keep the host game open. Reload the same level with the same hunters and human player count. Repeat any required triggers, collect keys and press **F12** when everyone is alive. A level reload uses the newly loaded equipment.

## Quick controls

| Action | Input |
| --- | --- |
| Co-op menu | F1, Xbox Y or PlayStation Triangle at the main menu. |
| Regroup living AI | V or left-stick click during gameplay. |
| Mark or restore a host checkpoint | F7 to mark, F12 to restore. |
| Network stats | F3 during a session. |
| Weapon and Edge wheel | Hold RB, R1 or R, aim with the right stick, then release. On keyboard, hold G, tap arrows and release G. |
| Wardrobe | Press F2 at character select. Use up/down to choose a hunter and left/right to preview outfits. |
| Keyboard for player 1 and pad for player 2 | In PC Settings, open Controls / Weapon wheel → Remap keyboard / mouse. Set the first pad to Player 2, back out and relaunch. |
| AI report | Press F8 during play to save up to 12 seconds of recent AI activity. |

## Testing and recovery

Use **Verify files** after a transfer and **Open player folder** to find saves, preferences, logs and reports. Setup failures are logged in `Runtime\build.log`. For visual issues, include the map, nearest landmark, graphics settings and a screenshot. Remove private paths, IP addresses and invite codes before sharing anything. Never attach a game image or your Runtime or Player folder.

Built by **Slingblade1170** using DirectXbox. Third-party notices are in the download's **Licenses** folder.

## Runtime source and credits

The [4.7 release](https://github.com/slingblade1170/Hunter-Rebirth/releases/tag/v4.7) includes **Hunter-Rebirth-4.7-Runtime-Source.zip** for developers. It contains the DirectXbox engine source, build instructions and third-party notices. Rebirth-specific runtime changes and build scripts are in the Windows download's `Builder.zip`. DirectXbox is distributed under GPL-3.0, with individual third-party components under their own licenses.

The builder uses Gyan's FFmpeg 9.0.2 full Windows build for local texture processing. [FFmpeg source at the build's recorded revision](https://github.com/FFmpeg/FFmpeg/tree/946fcce07b) and [Gyan's build information](https://www.gyan.dev/ffmpeg/builds/) are available separately. See `FFmpeg-build-info.txt` in the runtime source archive for configuration details.

This is an unofficial fan project. Keep your disc image, installed game files, saves and personal logs out of this repository.
