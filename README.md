`Release` でアップデートを確認

# Create: SkyLink

**Create: SkyLink** is a Minecraft 1.21.1 (NeoForge / Create 6.0+) addon designed for sky-island worlds, bringing weather- and altitude-reactive kinetic power generation, aerial mechanics, and the upcoming **KIP-OS** network & railway automation system.

---

## ⚡ Features (v0.01-alpha - First Release)

### 1. Mini Windmill（小型風力発電機）
- Generates rotational energy (RPM & SU) directly from wind currents.
- **Altitude Scaling**: Higher Y-levels produce stronger winds and higher RPM (`Y < 100`: 16 RPM, `Y >= 100`: 32 RPM, `Y >= 150`: 64 RPM).
- **Thunderstorm Boost**: During thunderstorms, harsh winds grant a **+20 RPM & +156 SU** storm bonus!

### 2. Solar Panel（ソーラーパネル）
- Generates clean rotational power under clear daylight skies (`32 RPM` at ground level).
- **Weather-Reactive**: Automatically halts (`0 RPM`) during rain or thunderstorms—unless built above the clouds (`Y >= 192`), where constant sunlight boosts output to `48 RPM`.

---

## 🗺️ Roadmap

- **v0.01-alpha (Current)**: Mini Windmill & Solar Panel kinetic generators, custom 16x16 pixel art textures, and custom Creative Tab banner.
- **v0.02-beta (Late Dec 2026)**:
  - **KIP-OS** (`Kip1` local, `Kip2` Card Key auth, `KIP3` global IP networking)
  - **KIP Tablet** with in-browser HTML Guide & frame-animation tutorials
  - **Auto Train Gate** & **Card Key** railway/base access control
- **v0.10-beta (2027)**: Sable vehicle speed-reactive ram-air turbines, KIP wireless audio streaming, and autopilot systems.

---

## 📦 Installation
1. Install **Minecraft 1.21.1** with **NeoForge** and **Create (6.0+)**.
2. Download the latest `-first-release.jar` from the [Releases](../../releases) page.
3. Place the `.jar` file into your `mods` folder and launch the game.
