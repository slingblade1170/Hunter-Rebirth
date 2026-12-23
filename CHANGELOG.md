# Hunter Rebirth changelog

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
