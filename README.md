# DESERT SURVIVOR — Wasteland Onslaught

An endless, fast‑paced survival shooter set in a hostile desert wasteland.  
Fight waves of mutated creatures, switch weapons on the fly, build massive combos, and level up as you try to survive as long as possible.

> **Play directly in your browser** – no installation, no dependencies. Just open `index.html`.

## 🎮 Gameplay

- **Twin‑stick style** with **auto‑aim** – your weapon always fires at the nearest enemy.
- **Dash** with invincibility frames to escape deadly situations.
- **Combo system** – kill enemies quickly to multiply your score.
- **Wave progression** – each wave spawns tougher and more varied enemies.
- **Leveling & XP** – gain levels to increase max health and restore HP.
- **Weapon arsenal** – Pistol, Shotgun, M416. Find weapon crates, manage ammo, and reload strategically.
- **World loot** – ammo drops, health packs, and hidden weapon upgrades.
- **Dynamic audio** – spatial sound effects, weapon‑specific firing sounds, and an immersive low‑fi synth engine.

## 🎯 Controls

| Key         | Action                     |
|-------------|----------------------------|
| `WASD` / `Arrow Keys` | Move the survivor          |
| `Space`     | Dash (invincible frames)   |
| `R`         | Reload current weapon      |
| `1`, `2`, `3` | Switch weapon (Pistol, Shotgun, M416) |
| Mouse       | Not needed – **auto‑aim** always targets the closest enemy |

## 👾 Enemy Types

| Enemy    | Description                               |
|----------|-------------------------------------------|
| Normal   | Standard feral ghoul                      |
| Runner   | Fast, fragile melee attacker              |
| Brute    | Slow, high‑HP behemoth                    |
| Wraith   | Phasing creature with partial invisibility|
| Bomber   | Explodes on death, damaging everything nearby |
| Elite    | Armored juggernaut with huge health       |
| Shaman   | Heals nearby allies                       |
| Spitter  | Ranged attacker – shoots acid projectiles |

Each wave increases enemy health and speed, keeping the challenge relentless.

## 🛠️ Weapons

| Weapon  | Damage | Fire Rate | Reload | Special              |
|---------|--------|-----------|--------|----------------------|
| Pistol  | 28     | Semi‑auto | 0.8s   | High crit chance     |
| Shotgun | 18x7   | Slow      | 1.3s   | Massive spread       |
| M416    | 14     | Very fast | 1.0s   | High ammo capacity   |

Find weapon crates scattered across the map to unlock the Shotgun and M416 permanently for that run.

## 📊 Scoring & Progression

- **Score = enemy base value × current combo**  
- Combo resets after ~2.2 seconds without a kill.  
- Every kill adds XP → level up → +8 max HP and immediate heal.  
- High score is saved in your browser (`localStorage`).  
- Waves get harder, and boss‑like elites start appearing after wave 3.

## 🔊 Audio

All sounds are procedurally generated using the Web Audio API – no external files.  
- Weapon‑specific firing sounds (pistol, shotgun, M416).  
- Spatial panning based on enemy position.  
- Dash, reload, explosion, and kill‑streak fanfares.  
- Mute button in the top‑right corner.

## 🗺️ Minimap

A live 110×110 minimap shows:
- Player (blue dot)
- Enemies (colored dots)
- Ammo pickups (green squares)
- Terrain obstacles (brown / green blocks)

## 🧠 Technical Highlights

- Pure HTML5 / CSS / JavaScript (no frameworks).  
- Canvas rendering with camera following, screen shake, and dynamic lighting flashes.  
- Custom audio synthesis for all sound effects.  
- Complex enemy AI: shaman healing, spitter ranged attacks, bomber explosions.  
- Dash i‑frames, collision with terrain, and smooth recoil animation.

## 🔧 How to Run

1. Save the provided HTML file as `index.html`.  
2. Double‑click it – the game runs in any modern browser (Chrome, Firefox, Edge).  
3. Click **START GAME** and survive as long as possible.

> **Note:** Audio requires a user interaction (the Start button initialises the AudioContext).

## 🏆 Credits

Created as a standalone single‑file game. Art, sound, and code by the developer.  
Inspired by classic arcade survival shooters and roguelite wave mechanics.
