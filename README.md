# RootSmart

**An intelligent, self-sustaining ceramic pot that feeds your plants through passive osmosis.**

A Three.js-based interactive 3D product prototype built as a capstone design project.

**🌱 Live prototype:** _(link will be added after deployment)_

---

## Overview

RootSmart is a two-chambered ceramic pot engineered to keep houseplants alive autonomously — no pumps, no timers, no complexity. A thin honeycomb semi-permeable membrane sits between a soil-filled upper chamber and a sealed nutrient-pod chamber below. Moisture gradients passively pull dissolved nutrients from the pod into the soil by natural osmosis, exactly when the plant needs them.

This repository contains an interactive 3D marketing & engineering prototype that lets users:

- **Rotate** the pot freely in 3D
- **Explode** the assembly to see every layer
- **Open the piano-hinged door** and watch the nutrient pod slide out
- **Follow a guided walkthrough** of the four functional zones
- **Monitor live sensor telemetry** (moisture, temperature, light, nutrient level)
- **Scroll** through product detail sections (features, how-it-works, stats, science)

---

## Key Features of the Prototype

| Area | Implementation |
|---|---|
| 3D model | Hand-tuned `LatheGeometry` ceramic profile, `ShapeGeometry` tropical leaves, canvas-drawn honeycomb membrane texture |
| Piano hinge | Physically modelled knuckles + pin + magnetic latch button |
| Nutrient pod | Single capsule with seam ring, metallic cap edge, branded NPK label |
| Interactions | Explode/collapse, latch open/close, walkthrough stepper, auto-rotate, multiple camera views |
| Sensor UI | Simulated real-time data feed with animated bars (moisture, temp, light, nutrient) |
| Scrollable page | Product · How It Works · Numbers · Science — fade-up animations via `IntersectionObserver` |

---

## Tech Stack

- **[Three.js](https://threejs.org/) r160** — 3D rendering (loaded via CDN import map)
- **Vanilla HTML / CSS / JS** — no build step, no bundler
- **Google Fonts** — Playfair Display + Inter
- **OrbitControls** — camera interaction

The entire prototype lives in a single `index.html` file (~47 KB).

---

## Running Locally

Because of the ES module import map, the file must be served over HTTP (not opened as `file://`).

```bash
# from the project folder
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

Any modern desktop browser works — Chrome, Safari, Firefox, Edge.

---

## Project Structure

```
rootsmart/
├── index.html          # The entire prototype
├── index.backup.html   # Earlier version (kept for reference)
└── README.md           # This file
```

---

## Controls Reference

| Control | What it does |
|---|---|
| **Drag** | Orbit the camera around the pot |
| **Scroll** | Zoom in / out (in hero) · scroll the page (below) |
| **Explode View** | Separates the four layers vertically |
| **Open Latch** | Swings the piano-hinged door and slides the nutrient pod out |
| **Walkthrough** | Step-by-step guided tour with camera focus |
| **Auto-Rotate** | Slow 360° turntable |
| **Reset** | Return to the default camera angle |
| **Product / Tech / App** pills | Preset camera views |

---

## Credits

Capstone project — RootSmart team.

3D engine: [Three.js](https://threejs.org/) (MIT).
Typefaces: Playfair Display & Inter (SIL OFL).
