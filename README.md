# 🛡️ 8086 Air Defense System (16-Bit Assembly)

An interactive **Air Defense Radar Simulation & Mini-Game** built purely in **16-bit x86 Assembly (TASM)** for DOS/DOSBox, featuring direct VGA Mode 13h graphics manipulation, Double Buffering, IFF target verification, electronic jamming, and PC Speaker sound effects.

---

## 🎥 Demo Video
> **[Watch the Project Demo Video Here](https://drive.google.com/file/d/1vCbVcRASbF6YhbuBgxpnMqYPc22hCCKA/view?usp=sharing)**  
*(Replace `YOUR_VIDEO_LINK_HERE` with your YouTube or Google Drive link)*

---

## 👥 Team Members
* **Maryam Ayman**
* **Heba Ayman**
* **Rawan Yasser**

---

## ✨ Key Features

### 1. 180-Degree Air Defense Radar (`Mode 1`)
* **IFF Target Identification:** Newly spawned or incoming targets initially appear in **Yellow (`UNK`)** and are dynamically verified into **Friend (`FRD` - Blue)** or **Enemy (`ENM` - Red)** the moment the sweep beam passes over them.
* **Live Target HUD:** Real-time, flicker-free target tracking table displaying Target ID, Classification, Angle, and Distance.
* **Auto-Interceptor Missile:** Automatically locks onto confirmed enemy targets entering the inner red danger zone (`radius < 50`) and launches an interceptor missile with explosion animations.
* **Electronic Jamming (`J`):** Simulates radar static interference using an LCG pseudo-random generator, temporarily disabling IFF verification and missile locking.
* **Interactive Controls:**
  * `Left Click` / `Right Click`: Spawn Enemy / Friend targets at cursor position.
  * `+` / `-`: Adjust radar sweep speed (`1` to `5`).
  * `T`: Cycle VGA DAC color palettes (Military Green, Cyan, Amber).
  * `P`: Pause / Resume simulation.
  * `C`: Clear all active targets.
  * `S`: Export active radar snapshot to `LOG.TXT` via DOS File I/O (`INT 21h`).

### 2. Radar Defense Mini-Game (`Mode 2`)
* **360° Tactical Defense:** Protect the central base by shooting incoming red enemy targets while sparing green friendly units.
* **Smart Threat Tracker:** Continuously calculates the distance to the closest enemy threat and updates status (`LOW`, `MEDIUM`, `HIGH DANGER!`).
* **Progressive Difficulty:** Dynamic leveling system that increases target speed as the player's score rises.

---

## ⚙️ Technical Highlights
* **Double Buffering & VSync (`03DAh`):** Eliminates screen tearing and flickering using separate virtual memory segments (`BUFFER_SEG`, `BG_SEG`, `GAME_BUF_SEG`) and 32-bit `REP MOVSD` block transfers.
* **Fixed-Point Math & Lookup Tables:** Pre-calculated `SIN` and `COS` tables avoid floating-point overhead on the 8086 architecture.
* **Graphics Algorithms:** Custom implementations of **Bresenham's Line & Circle** algorithms and **DDA** line drawing in VGA Mode `13h` (`320x200`, 256 colors).
* **Direct Hardware I/O:**
  * VGA DAC palette manipulation via ports `03C8h` and `03C9h`.
  * Non-blocking PC Speaker audio synthesis via PIT ports `43h`, `42h`, and `61h`.

---

## 🚀 How to Run (DOSBox + TASM)

1. Open **DOSBox** and mount your project directory:
   ```bat
   mount c C:\(\path\to\project\)
   c:
   ```
2. Assemble and link the source code using **TASM** and **TLINK**:
   ```bat
   tasm radar.asm
   tlink radar.obj
   radar.exe
   ```
