<p align="center">
  <img src="assets/banner.svg" alt="Sunset Dojo: Shadow Duel Animated Banner" />
</p>

<h1 align="center">Sunset Dojo: Shadow Duel</h1>

<p align="center">
  <a href="https://matheeshkumar368.github.io/dojo-shadow/"><strong>Play Live (GitHub Pages)</strong></a>
  · Single-File HTML5 Canvas · Procedural Web Audio · Zero External Dependencies
</p>

---

## Highlights

- **Anatomical Silhouette Fighters & Cloth Physics:** Forward-Kinematics skeletal rig with tapered muscular limbs, foot-to-floor grounding, rim lighting, 4-segment headband/sash cloth tails, and a **6-stage martial arts jump** (`JUMP_PREP` → `JUMP_TAKEOFF` → `JUMP_RISE` → `AIR_ATTACK` → `JUMP_FALL` → `LAND_RECOVERY`).
- **9-Weapon Arsenal + Flagship `BLOOD REAPER`:**
  - `Katana`, `Dual Swords`, `Long Sword`, `Twin Daggers`, `Spear`, `Nunchucks`, `Battle Axe`, `Bo Staff`, and the legendary **Blood Reaper** kusarigama (curved gold-and-obsidian spiked scythe, crimson rivet gems, Verlet gold chain, spiked ring counterweight, `Reaper Guillotine`, and `Blood Storm` special).
- **3 Dynamic Arenas:**
  - **Sunset Dojo** (drifting embers, Torii gate, pagodas, maple leaves)
  - **Moonlit Bamboo Forest** (swaying bamboo, mist, teal fireflies)
  - **Stormy Pagoda Rooftop** (rain, floor splashes, lightning & procedural thunder)
- **5 Game Modes:** `1P VS AI` (`EASY` / `NORMAL` / `HARD`), `TOURNAMENT` (4-tier boss ladder ending with Grandmaster Shadow), `SURVIVAL` (endless waves with 30% HP recovery), `2P LOCAL`, and `PRACTICE DOJO` (live hitboxes, hurtboxes, pushboxes, and frame-data bar).
- **Armory, Economy & Shell:** Coin economy, Levels 1–5 weapon/gear upgrades, cosmetic aura trails, tabbed `SETTINGS` (`Audio` mixer, `Controls` keybind remapper & drag-and-drop touch layout editor, `Graphics` shake/VFX/FPS), Gamepad support, and `localStorage` persistence.

---

## Controls

| Action | Player 1 (Keyboard) | Player 2 (`2P LOCAL`) | Gamepad |
| :--- | :--- | :--- | :--- |
| **Move** | `A` / `D` | `←` / `→` | Left Stick / D-Pad |
| **Jump** | `W` | `↑` | Left Stick Up / D-Pad Up |
| **Crouch** | `S` | `↓` | Left Stick Down / D-Pad Down |
| **Punch / Air Slash** | `J` (`S + J` Heavy w/ Reaper) | `1` / `Numpad 1` | `X` / `Square` |
| **Kick / Sweep / Jump Kick** | `K` (`S + K` Sweep) | `2` / `Numpad 2` | `A` / `Cross` |
| **Shuriken** | `L` | `3` / `Numpad 3` | `B` / `Circle` |
| **Shadow Special / Blood Storm** | `U` | `0` / `Numpad 0` | `Y` / `Triangle` |
| **Pause / Reset (Practice)** | `Esc` or `P` / `R` | — | `Start` |

*(All Player 1 keys and virtual touch controls can be customized in **Settings → Controls**.)*

---

## Run Locally

Just open `index.html` in any modern browser, or serve it locally:

```bash
python -m http.server 8765
```

Then visit `http://localhost:8765/index.html`.
