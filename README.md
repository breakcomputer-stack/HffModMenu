# ⚡ BreakComputer v5.0 — Human: Fall Flat Mod Menu

A feature-packed, purple-black-white themed **BepInEx** mod menu for **Human: Fall Flat** built with C# and Unity IMGUI.

> ⚠️ **Important Note:** This is a newly created mod menu (early release). **It works in Offline (Singleplayer) mode and in Online Multiplayer when you are the Host of the lobby** — it will not work when joining another player's lobby (Client mode), and some features may behave unpredictably on certain custom maps.

---

## ✨ Features

### 🔮 Powers
- **Fly Mode** (`WASD` + `Space` / `Ctrl`) with adjustable flight speed
- **No-Clip** (Walk through walls and locked doors)
- **Telekinesis** (`E` Grab/Drop | `F` Launch | `R` Freeze in mid-air | `V` Clone object | `Scroll` Distance)
- **Portal Gun** (`1` Blue Portal | `2` Purple Portal — instant two-way teleportation)
- **Spider Grapple Hook** (Hold `G` to swing and pull toward surfaces)
- **Time Rewind** (Hold `Backspace` to rewind your movement up to 10 seconds)
- **Air Freeze** (`Z` to lock your character in mid-air)
- **Kinetic Repulsor Shield** (Pushes away nearby objects automatically)
- **Anti-Grab & God Mode** (Prevents void deaths and stops other players from grabbing you)

### 🏃 Movement
- **Walk Speed Boost** slider
- **Jetpack Boosters** (Hold `Space` for thruster lift)
- **Super Dash** (`Left Shift` directional impulse)
- **Super Jump** & **Super Climb Strength**
- **Gravity Flip** & **Zero-Friction Ice World**

### 📍 Teleportation
- **Save / Load Waypoint** (`F2` Save | `F3` Teleport)
- **Blink Teleport** (`T` to teleport where you are looking)
- **Skip to Next Checkpoint**
- **Player Teleport & Bring All** (Online Host only)

### 👁️ Visuals
- **Player ESP** (Boxes and distance indicators)
- **Physics Object ESP**

### 💥 Chaos & Fun
- **Black Hole Vortex** (Hold `B` to pull and swirl all nearby physics objects)
- **Prop Cannon** (`Middle Mouse Click` to fire cloned objects)
- **Shockwave** & **Map Earthquake**
- **Character Size Scaler** (`0.3x` to `3.5x`) & **Game Time Speed (Slow-Mo)**
- **Tornado Spin Mode** & **Launch All Players (Online Host only)**

---

## ⌨️ Controls & Hotkeys

| Key | Action |
| :--- | :--- |
| `Insert` / `F1` | Open / Close Mod Menu |
| `E` | Grab / Drop object (Telekinesis) |
| `F` | Throw grabbed object |
| `R` | Freeze grabbed object in mid-air |
| `V` | Clone targeted or grabbed object |
| `1` / `2` | Place Portal 1 / Portal 2 |
| `G` (Hold) | Fire Grapple Hook |
| `B` (Hold) | Spawn Black Hole Vortex |
| `Backspace` (Hold) | Rewind Time |
| `Z` | Toggle Air Freeze |
| `Left Shift` | Super Dash |
| `T` | Blink Teleport to crosshair |
| `F2` / `F3` | Save Position / Load Position |
| `Middle Click` | Fire Prop Cannon |

---

## 📦 Installation

1. Install **BepInEx 5.x** into your *Human: Fall Flat* game directory.
2. Download `HFFModMenu.dll` from this repository.
3. Place `HFFModMenu.dll` inside `Human Fall Flat\BepInEx\plugins\`.
4. Launch the game in **Offline** mode or host an **Online** lobby, then press **`Insert`** or **`F1`** to open **BreakComputer**.
