# Shadow Duel — Sunset Dojo Chronicles (`v1.0`)

A standalone HTML5 Canvas 2D silhouette martial arts fighting game featuring 9 weapons (including the legendary **Blood Reaper**), Story Mode with 4 unique bosses & Phase 2 awakenings, Endless Survival, 2P Local Versus, Dojo Shop & Upgrades, Training Dojo with live hitbox/frame-data overlays, and procedural Web Audio SFX.

---

## Controls Reference

| Action | 1P Keyboard (Default) | 2P Local (Player 2) | Mobile Touch |
| :--- | :--- | :--- | :--- |
| **Move Left / Right** | `A` / `D` (or `ArrowLeft` / `ArrowRight`) | `ArrowLeft` / `ArrowRight` | Virtual Joystick (Left / Right) |
| **Dash / Combat Roll** | Double-tap `A` or `D` (`S` + double-tap to Roll) | Double-tap `Left` or `Right` (`Down` + double-tap) | Flick Virtual Joystick |
| **Jump** | `W` (or `ArrowUp`) | `ArrowUp` | Virtual Joystick (Up) |
| **Crouch / Block Low** | `S` (or `ArrowDown`) | `ArrowDown` | Virtual Joystick (Down) |
| **Punch / Weapon Combo** | `J` | `1` (or `Numpad 1`) | **Fist** Button |
| **Kick / Sweep (`Down+Kick`)** | `K` | `2` (or `Numpad 2`) | **Foot** Button |
| **Shuriken** | `L` | `3` (or `Numpad 3`) | **Shuriken** Button |
| **Shadow Special** | `U` (when meter is full) | `0` (or `Numpad 0`) | **Special** Button (glowing) |
| **Pause / Mute** | `Esc` or `P` / `M` | `Esc` or `P` / `M` | Top-Center `\|\|` / Speaker Icon |

> All 1P keybinds and touch button positions/sizes can be customized in **Settings → Controls**.

---

## Play Locally

1. **Direct Open:** Double-click `index.html` to play immediately in any modern browser (zero external dependencies).
2. **Local Server (Recommended for PWA / Offline Cache Testing):**
   ```bash
   python -m http.server 8000
   ```
   Then open `http://localhost:8000` in Chrome, Edge, Firefox, or Safari.

---

## Free Hosting (GitHub Pages)

1. Push the project folder to your GitHub repository:
   ```bash
   git add .
   git commit -m "Release v1.0 with PWA support"
   git push origin main
   ```
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
4. Your game will be live at `https://<your-username>.github.io/<repo-name>/` with full offline PWA installability.

---

## Optional App Wrappers

- **Desktop (`.exe` / `.app`):** Wrap this folder with **Tauri** or **Electron** pointing `frontendDist` / `loadFile` directly at `index.html`—no build bundler required.
- **Android (`.apk`):** Initialize **Capacitor** (`npx cap init`, set `webDir: "."`, `npx cap add android`, `npx cap sync`) to package `index.html`, `manifest.json`, and `icon.svg` into a native fullscreen Android app.
