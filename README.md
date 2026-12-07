# holo-house-architect
Iron Man–style 3D holographic house builder using MediaPipe Hands and OpenCV. Pinch parts from a 3D box, move them in 3D space, snap pieces together, and orbit with two hands.
HOLO-HOUSE-ARCHITECT
# HOLO-HOUSE-ARCHITECT

**Holo House Architect** (`IRONHAND`) is a real-time 3D holographic hand interface and modular house builder built in Python using **MediaPipe Hands**, **OpenCV**, **NumPy**, and **SciPy** with a pure wireframe renderer (no OpenGL needed). Instead of clicking menus with a mouse, you reach into a virtual 3D Parts Box with your hand, pinch building pieces, drag them through 3D space, snap walls and roofs together, and orbit your house with two hands!

## 🦾 Holo House Architect - 3D Hand-Tracked Wireframe Builder

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square)
![MediaPipe](https://img.shields.io/badge/Vision-MediaPipe%20Hands-orange?style=flat-square)
![OpenCV](https://img.shields.io/badge/Renderer-OpenCV%20Wireframe-cyan?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active%20Build-brightgreen?style=flat-square)

A complete Iron Man–style holographic hand interface and modular 3D house builder powered by webcam hand tracking. Grab 3D house components from a virtual box, position them in 3D space, snap pieces into an assembly, and rotate the camera view with hand gestures!

## 📋 Table of Contents

- [Features](#features)
- [System & Library Requirements](#system--library-requirements)
- [Anaconda Environment Setup](#anaconda-environment-setup)
- [Installation](#installation)
- [How We Built It (Step by Step)](#how-we-built-it-step-by-step)
- [Gestures & Controls](#gestures--controls)
- [Code Structure](#code-structure)
- [Technical Challenges & Solutions](#technical-challenges--solutions)
- [Performance Tuning](#performance-tuning)
- [Troubleshooting](#troubleshooting)
- [Future Enhancements](#future-enhancements)
- [Credits](#credits)
- [License](#license)

## ✨ Features

- **🖐️ Real-Time Hand Tracking:** Tracks 21 2D screen landmarks and 3D world landmarks per hand using MediaPipe Hands.
- **🤏 Pinch-to-Grab & Release-to-Snap:** Pinch inside the 3D Parts Box to spawn and grab a new part, or pinch an existing part to move and snap it into place.
- **🏠 Modular 3D House Parts:** Includes `FLOOR`, `WALL`, `WINDOW`, `DOOR`, `ROOF`, and `CHIMNEY` wireframe meshes (plus standalone `sphere`, `house`, and `cube` holographic modes).
- **🔄 Two-Hand View Orbiting:** Move and tilt two hands together to rotate/orbit the 3D house assembly.
- **📉 One Euro Landmark Smoothing:** Reduces finger/palm jitter when holding still while keeping fast movement responsive.
- **💡 Holographic HUD & Glow:** Features depth-dimmed back edges, rotating HUD rings, scanlines, and toggleable glow bloom.

## 🛠️ System & Library Requirements

| Component / Library (`Kütüphane`) | Purpose in Project | Notes |
|---|---|---|
| **Python (3.10 recommended)** | Core runtime environment | Managed via Anaconda (`ironhand` env) |
| **Anaconda / Miniconda** | Environment & package management | Isolates dependencies cleanly |
| **Webcam / Camera** | Live video input for hand tracking | Built-in or USB camera |
| **`opencv-python` (`cv2`)** | Video capture, mirroring, 2D wireframe drawing, scanlines & glow | Pure OpenCV renderer (no OpenGL needed) |
| **`mediapipe`** | Real-time 2D & 3D hand landmark detection | Detects pinch, open palm, and hand pose |
| **`numpy`** | Vector/matrix math, depth sorting & array processing | Used for 3D transforms and filtering |
| **`scipy`** | `Rotation` and `Slerp` for 3D orientations & smooth orbiting | Handles multi-axis 3D rotations |

## 🐍 Anaconda Environment Setup

We used **Anaconda** to create an isolated environment (`ironhand`) and install all required libraries (`kütüphaneler`) without cluttering the base Python installation.

1. Open **Anaconda Prompt** (or your terminal).
2. Create a new environment named `ironhand`:

   ```bash
   conda create -n ironhand python=3.10 -y
   ```

3. Activate the environment:

   ```bash
   conda activate ironhand
   ```

4. Install the required libraries (`kütüphaneler`):

   ```bash
   pip install opencv-python mediapipe numpy scipy
   ```

## 📦 Installation

1. Clone or download the `holo-house-architect` repository to your computer:

   ```bash
   git clone https://github.com/YOUR-USERNAME/holo-house-architect.git
   cd holo-house-architect
   ```

2. Activate your Anaconda environment:

   ```bash
   conda activate ironhand
   ```

3. (Optional) Install from a `requirements.txt` file:

   ```bash
   pip install -r requirements.txt
   ```

4. Run the application:

   ```bash
   python ironhand_3d_builder.py
   ```

## 🧱 How We Built It (Step by Step)

1. **Environment & Dependencies:** Created the `ironhand` Conda environment and installed `opencv-python`, `mediapipe`, `numpy`, and `scipy`.
2. **Camera Discovery & Warm-Up:** Built camera probing across device indices and Windows backends (`DSHOW`, `MSMF`, `ANY`) with frame warm-up reads so resolution changes don't fail silently.
3. **Hand Feature & Pinch Extraction:** Computed palm center, pinch midpoint (between thumb tip `4` and index tip `8`), normalized pinch ratio with hysteresis (`PINCH_GRAB` / `PINCH_RELEASE`), and scale-based depth (`z_depth`).
4. **Smoothing Filter:** Added a **One Euro** filter (`OneEuro`) to stabilize palm, depth, and pinch coordinates across frames.
5. **3D Wireframe Meshes:** Constructed 3D line segments for modular house pieces (`FLOOR`, `WALL`, `WINDOW`, `DOOR`, `ROOF`, `CHIMNEY`) and standalone holographic shapes.
6. **3D Projection & Hologram Compositor:** Applied 3D rotations and perspective scaling, sorted parts back-to-front by depth, dimmed back edges, and layered scanlines + Gaussian glow over the mirrored video feed.
7. **3D Parts Box, Snapping & Two-Hand Orbit:** Added a left-side 3D Parts Box menu, grab-with-offset movement, release snapping onto nearby parts, and two-hand `view_rot` orbiting.

## 🎮 Gestures & Controls

### Hand Gestures

- **Pinch Inside 3D Parts Box:** Spawns a new 3D part (`FLOOR`, `WALL`, `WINDOW`, `DOOR`, `ROOF`, or `CHIMNEY`) and attaches it to your pinch point.
- **Pinch Existing Part:** Grabs and drags an already-placed part in 3D space.
- **Release Pinch:** Snaps the held part onto nearby compatible parts (e.g., roofs/chimneys onto walls, walls onto floors) and turns it green (`snapped`).
- **Two Hands:** Move or tilt both hands together to orbit/rotate the 3D house view.

### Keyboard Controls

- **`Z`** — Undo the last placed part
- **`C`** — Clear all placed parts
- **`G`** — Toggle holographic glow effect
- **`Q` / `ESC`** — Quit the application

## 🧩 Code Structure

- **`OneEuro`** — Adaptive low-latency filter for smoothing hand coordinates.
- **`make_part_meshes()` & `HousePart`** — Defines 3D wireframe geometry and state (`pos3d`, `scale`, `rot`, `snapped`) for each house part.
- **`project_point()` & `draw_part_3d()`** — Rotates, projects, depth-orders, and renders 3D wireframe parts onto the overlay layer.
- **`draw_parts_box()` & `hit_test_box()`** — Renders the 3D Parts Box menu and detects which part slot your pinch point hovers over.
- **`extract_hand()` & `draw_hand()`** — Extracts MediaPipe hand features/pinch state and draws the holographic hand skeleton.
- **`find_nearest_part()` & `snap_part_to_assembly()`** — Handles part selection and snapping on pinch release.
- **`open_camera()` & `main()`** — Opens the camera stream, runs the MediaPipe + OpenCV loop, handles two-hand orbiting, and processes keyboard shortcuts.

## 🔧 Technical Challenges & Solutions

- **Pinch Flickering Near Thresholds:** Solved using pinch hysteresis (`PINCH_GRAB = 0.30` to close, `PINCH_RELEASE = 0.55` to open) so holding or dragging doesn't accidentally drop parts mid-move.
- **Hand Landmark Jitter vs. Motion Lag:** Solved with a `OneEuro` filter that smooths stationary jitter while keeping quick hand movements responsive.
- **3D Visual Depth Ordering:** Solved by sorting parts back-to-front based on transformed depth and dimming back-facing segments relative to front-facing ones.
- **Camera Initialization Issues on Windows:** Solved by scanning multiple indices and backends (`DSHOW`, `MSMF`, `ANY`) with warm-up reads and checking OS camera permissions/device status.

## 📊 Performance Tuning

- **Resolution (`WIDTH`, `HEIGHT`):** Default is `1280` x `720`; lower to `640` x `480` if your FPS is low.
- **MediaPipe Complexity (`MODEL_COMPLEXITY`):** Set to `0` for faster FPS or `1` for higher landmark accuracy.
- **Glow Toggle (`G`):** Toggle off the multi-pass blur/add glow if you want extra headroom on integrated graphics.

## 🔍 Troubleshooting

- **Camera Not Found / Frame Failed:**
  - Verify camera access is enabled in your OS privacy settings (on Windows: **Settings > Privacy & security > Camera > Let desktop apps access your camera**).
  - Close other apps using the camera (browsers, video call apps, OBS) and check **Device Manager** under **Cameras** for driver errors.
- **Part Not Grabbing:**
  - Bring your thumb tip and index tip closer together so the pinch ratio drops below `PINCH_GRAB` (`0.30`), and position your pinch midpoint directly over the box slot or near the part center.
- **MediaPipe Import Error:**
  - Confirm your Anaconda `ironhand` environment is activated (`conda activate ironhand`) and `mediapipe` is installed in that environment.

## 🚀 Future Enhancements

- **Single-Part Rotation:** Rotate an individual held wall or roof piece by twisting your hand/wrist while pinching.
- **Multi-Wall Room Snapping:** Snap four walls cleanly around the perimeter of a `FLOOR` slab.
- **Save & Load Blueprints:** Export and reload custom 3D house builds to/from JSON.
- https://youtu.be/IaaRWGBjwbI

## 🙌 Credits

- Built with **MediaPipe Hands**, **OpenCV**, **NumPy**, and **SciPy**.
- Inspired by Iron Man–style holographic interfaces.

## 📄 License

This project is open-source for learning, experimentation, and personal projects. Add a `LICENSE` file (such as MIT) to the repository if you want to specify formal terms.
