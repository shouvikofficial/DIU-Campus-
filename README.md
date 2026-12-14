![DIU Campus](docs/cover.svg)

# 🏫 DIU Campus — OpenGL Computer Graphics Project

<p align="center">
  <img src="https://img.shields.io/badge/Language-C++-blue?style=for-the-badge&logo=c%2B%2B"/>
  <img src="https://img.shields.io/badge/Graphics-OpenGL%20%2F%20GLUT-red?style=for-the-badge&logo=opengl"/>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows"/>
  <img src="https://img.shields.io/badge/Audio-WinMM-green?style=for-the-badge"/>
</p>

> A fully animated 2D/3D simulation of the **Daffodil International University (DIU)** campus, built using **C++**, **OpenGL**, and **GLUT**. Features real-time animations, classic Computer Graphics algorithms, background music, and interactive controls.

---

## 🎬 Features

### 🏙️ Campus Scene
- Full DIU campus layout with **AB-01 building**, mosque, guardroom, innovation lab, gate, and roads
- Detailed **windows, doors, trees, bushes, and grass**
- Animated **cars and bus** moving along the road

### 🌤️ Sky & Environment
- Gradient sky background from light cyan to deep blue
- **Animated clouds** drifting across the sky
- **Flock of 4 birds** flying in V-formation with flapping wings
- **3D-shaded Sun** with glowing layers and 8 directional rays

### ⚽ Football Match
- 6 players (Blue team vs Red team) positioned on the field
- **3D-shaded football** with pentagon patches, gradient shading, and specular highlight
- Ball **bounces** across the field with a dynamic shadow

### 👨 Human Figures
- Reusable `humanDy()` figures used for players and campus students

### 🎵 Background Music
- DIU theme song plays on animation start (`.wav` format, Windows Multimedia API)

---

## 🖥️ Controls

| Key | Action |
|-----|--------|
| `m` | ▶️ Start animation + play DIU theme song |
| `s` | ⏹️ Stop animation + stop music |

---

## 🧮 Computer Graphics Algorithms Used

| Algorithm | Applied To |
|-----------|-----------|
| **Midpoint Circle Algorithm** | Sun body (3 concentric gradient layers) |
| **Bresenham's Line Algorithm** | Sun rays (8 directional beams) |

---

## 🔧 Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | C++ |
| Graphics Library | OpenGL + GLUT (FreeGLUT) |
| Windowing | GLUT |
| Audio | Windows Multimedia API (`winmm`) |
| Platform | Windows |

---

## 📁 Project Structure

```
DIU-Campus/
│
├── main.cpp              # Main source file (all rendering & logic)
├── diu_theme_song.wav    # Background music (required at runtime)
├── main.exe              # Compiled executable
└── README.md
```

---

## ⚙️ Build & Run

### Prerequisites
- MinGW / g++ compiler (Windows)
- FreeGLUT library
- OpenGL / GLU

### Compile Command
```bash
g++ main.cpp -o main.exe -lfreeglut -lopengl32 -lglu32 -lwinmm
```

### Run
```bash
./main.exe
```
> ⚠️ Make sure `diu_theme_song.wav` is in the **same folder** as `main.exe`

---

## 🎨 Shapes & Primitives Used

| Shape | OpenGL Primitive | Used For |
|-------|-----------------|----------|
| Rectangle | `GL_QUADS` | Buildings, road, field, vehicles |
| Triangle | `GL_TRIANGLES` | Tree canopy, human feet, rooftops |
| Line | `GL_LINES` | Window frames, gate bars, outlines |
| Point | `GL_POINTS` | Bresenham sun rays |
| Polygon | `GL_POLYGON` | Human face, building panels |
| Filled Circle | `GL_TRIANGLE_FAN` | Wheels, football, sun, clouds |

---

## 🌳 Tree Structure (Example)

```
      /\         ← GL_TRIANGLES (top leaf layer)
     /  \
    /----\
   /      \      ← GL_TRIANGLES (middle leaf layer)
  /--------\
 /          \    ← GL_TRIANGLES (bottom leaf layer)
/------------\
    |    |       ← GL_QUADS (trunk)
    ------
```

---

## ⚽ 3D Football Technique

The football is rendered using **7 layered circles** to simulate a 3D sphere in 2D OpenGL:

```
Layer 1: Dark gray outline ring   → edge depth
Layer 2: Mid gray (offset)        → shadow hemisphere
Layer 3: Light gray               → gradient transition
Layer 4: White (offset upper-left)→ lit hemisphere
Layer 5: Black pentagon patches   → real football markings
Layer 6: White specular dot       → light reflection highlight
```

---

## 🕐 Animation System

Uses `glutTimerFunc` with a **fixed 16ms interval (60 FPS)** for consistent animation speed across all screen sizes and hardware:

```cpp
void timerFunc(int value) {
    if(animRunning) {
        objMove();
        glutTimerFunc(16, timerFunc, 0); // fires every 16ms = 60 FPS
    }
}
```

---

## 👨‍💻 Author

**Shouvik Dhali** — CSE graduate, Daffodil International University; research & development

- GitHub: https://github.com/shouvikofficial
- Portfolio: https://shouvikdhali.vercel.app/
- LinkedIn: https://www.linkedin.com/in/mehshouvik420  

---

## 📜 License

This project is for **academic/educational purposes** as part of a Computer Graphics course at DIU.
