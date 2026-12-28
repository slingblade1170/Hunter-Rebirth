# Hunter Rebirth changelog

## 5.1 Preview · December 27, 2026

The [5.1 launcher](https://github.com/slingblade1170/Hunter-Rebirth/releases/tag/v5.1-preview) builds both 5.1 Preview and Direct Play 4.7 from your own US Xbox game. The 5.1 button uses **Sandbox Player**. The 4.7 button uses **Player**. [See the upgrade steps](README.md#portable-saves-and-upgrades) before bringing over a campaign.

### Cheats and campaign options

Press **F2** at the title or pause screen, or open **PC Settings → Cheats / New Game+**. Controller shortcuts are **X** on Xbox, **Square** on PlayStation and **Y** on Switch. At character selection, F2 still opens Wardrobe. Hunter highlights moved to the graphics settings.

- **Hunters** adds God mode, infinite Conviction, unlimited shared lives, instant revival, and independent movement and attack speed settings from 100% to 200%.
- **Arsenal** adds infinite ammo, rapid fire, unlimited durability for the chainsaw, all weapons, all powers, max XP and stats, and one-hit kills. The weapon grant fills pickup slots and keeps variants you already own.
- **World** adds freezing, a switch for enemy spawns, enemy health from 50% to 400%, super knockback, big heads, slow motion and a command to bring living teammates to the host.
- **Campaign** lets you start directly on any of 30 levels or start New Game+ with each played hunter’s XP, rank and Edge awards from the latest eligible save. New Game+ sets a minimum of double enemy health. A completed campaign is optional. Level select applies only to a new campaign.
- Settings start off each launch. **Disable all cheats** resets switches and multipliers. Granted progression and equipment can stay in the current run and its saves. Turn off Freeze enemies and Stop enemy spawns before required encounters.

### Native LAN and internet co-op

This release includes the 5.0 Native Preview work and the 5.1 synchronization fixes.

- **F1** at the title opens co-op. Left or right switches between Native and Stream. Native uses each PC’s local graphics and audio. Stream sends the host’s picture and audio to guests.
- The host determines inputs, timing, random seed, AI, life settings and cheat choices. Guests apply ordered steps, recover missing inputs and reconcile hunter and enemy state against host updates. The network version check blocks incompatible Native builds.
- Fixed a disconnect when one peer killed an enemy that was still alive on the other. Guest damage processing now applies the host’s accepted health result before deciding whether the target died. Health updates preserve extra co-op HP. A missed nonfatal contact can correct health without a second knockback.
- **F3** shows simulation rate, round-trip time, queued ticks and bandwidth. Each PC keeps its own resolution and texture settings.
- Native currently requires **New Game**. There is no joining in progress, save transfer, Quick Resume or F7/F12 rescue in Native. If someone leaves or the simulations stay out of sync, restart all copies and create a new party. Use Stream to continue a host save.

### Testing notes

The final two-instance opening test on one PC matched all four hunters across 467 recorded positions after correction, with no sampled enemy death disagreement. Both instances had a median 60 FPS at 1080p. Brief state differences were recorded in testing. Earlier runs also showed graphics stalls with test capture enabled. The last run passed with capture off. Simulated internet delay and local UDP tests do not cover real home routers, separate networks, or a full campaign. [Report a problem](https://github.com/slingblade1170/Hunter-Rebirth/issues) with your mode, level and active options.

## Direct Play 4.7 · December 23, 2026

This Windows prerelease includes all changes since the last public build, [3.5](https://github.com/slingblade1170/Hunter-Rebirth/releases/tag/v3.5). Update every PC before starting a network session.

### 4.7 · Sewers 3, boss scenes and guest video

- **Invisible enemies and allies.** Increased the number of characters the game can track in Sewers 3, Sewers 2, Catacombs, Death Row, Graveyard, Hospital 2 and City Streets. This targets invisible spiders and flamethrower enemies, missed hits and AI hunters returning from death with only their weapons visible.
- **Final boss scenes.** Restored gun attachments after the opening frames of the late boss sequences, corrected Martyr’s left and right pistols and kept cinematic weapons visible over a wider range of camera angles.
- **LAN and internet video.** The host spreads packets across recovery groups to handle bursts of packet loss. When a frame cannot be recovered, the guest holds the last complete image and requests a fresh frame. You may see a brief pause while the stream catches up.

### 4.5–4.6 · Scenery and regroup

- Hospital 1, Hospital 2 and the Morgue show walls, floors and furniture earlier as the camera approaches a doorway. The visibility pass also covers 27 more maps, including the sewers, mansion and attic. Distant rooms may still clip when the party spreads out.
- AI hunters prioritize enemies they can reach in melee. Tap **V** or click the **left stick** to regroup. New rescue attempts wait until the call ends, and allies can defend themselves on the way back.
- Added checks for missing hunter data when the party changes.

### 4.3–4.4 · Camera, checkpoints and stability

- **Wide** and **Far** give human players more room to separate. For maximum space, choose **Graphics / FPS → Camera view → Far** and leave **Co-op camera** on. Scripted sequences and locked arenas can still constrain movement.
- Judge steps toward enemies when facing the wrong way and closes in with his sword if he cannot line up a crossbow shot. Stuck teammates try to follow a recent stretch of a human player’s route.
- The hospital roof draws scenery sooner. Fixed a host cleanup crash and added checks when PC Settings closes or changes screens.
- A host checkpoint survives a failed objective that sends the party back to the main menu. Keep the host game open, reload the marked level with the same hunters and human player count, and press **F12** once everyone is alive. Avoid pressing F7 again first.

### 4.2 · Shared lives and rescue controls

- All human players, including guests, can spend a shared life to respawn. With no AI standing, automatic respawn uses an available life after three seconds of gameplay. A living AI gets up to eight seconds to attempt a free rescue. A rescue can still work at zero lives.
- **F7** marks one spot for the party when all hunters are alive on solid ground. **F12** restores the party’s positions, health, conviction and shared lives. Both keys are host-only and work in local, LAN and internet play.
- The mark lasts until the host exits or replaces it. Enemy damage, objectives, pickups, XP, doors and keys stay as they are. A locked boss fight keeps the party inside the arena. In the same level, the mark can restore ammo for pickup weapons still carried. After reloading, collect required keys and repeat any necessary triggers before restoring. Weapons and ammo come from the reloaded level.
- Restored the lion statue’s original texture in both mansion interiors.

### 4.0–4.1 · AI teammates and equipment

- **AI teammates → Off** leaves unused character slots empty. Only humans can collect dropped keys. AI hunters can fire and reload pickup guns, switch back when empty and avoid using rockets at close range.
- AI hunters get 25% more health and conviction. Changing control preserves the percentage left, and repeated loads do not stack the bonus.
- A guest keeps their seat until the host confirms a disconnect. Corrected the shotgun wheel entry and cleared stale damage indicators after a respawn or control change.

### 3.6–3.9 · Progression, combat and menus

- Preserved campaign progress when hunters drop out and prevented negative life credits from breaking saves. Character Stats now shows level, progress, Strength and Accuracy. Gold bonuses are already included.
- Human players can move through AI teammates. Updated attack timing and regroup behavior, and added recovery for ordinary zombies stuck in a damage-immune state.
- Added HD pause art and four updated hunter portraits. Enabled a wider gameplay camera, kept guest video at 16:9 and disabled the idle main-menu movie.
- The host can skip a video frame when the queue is full. Session logs include gameplay and rendering timing to help diagnose stalls.

## Earlier releases

[Direct Play 3.5](https://github.com/slingblade1170/Hunter-Rebirth/releases/tag/v3.5) introduced private internet invites, LAN discovery, regroup controls, the optional three-life minimum, ultrawide support and subtitle timing changes. See the [release history](https://github.com/slingblade1170/Hunter-Rebirth/releases) for earlier builds.
