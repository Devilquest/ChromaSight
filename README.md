<div align="center">

<img src="images/icon-192.png" alt="ChromaSight Logo" width="96" />

# ChromaSight

**Real-world color picker for identifying colors using the device camera, with HEX, RGB, and HSL color values.**

[![Version](https://img.shields.io/badge/version-1.1.1-blue.svg)](#changelog)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg)](LICENSE)
[![Live Site](https://img.shields.io/badge/Live%20Site-Visit-10b981.svg)](https://devilquest.github.io/ChromaSight/)

**[Open ChromaSight](https://devilquest.github.io/ChromaSight/)**

</div>

---

## Table of Contents
- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [How it Works](#how-it-works)
- [Motivation](#motivation)
- [Getting Started](#getting-started)
- [Architecture & Technologies](#architecture-and-technologies)
- [Credits & Contact](#credits-and-contact)
- [Changelog](#changelog)
- [License](#license)

---

## About the Project

ChromaSight is a client-side web application for color measurement. It captures video frames from device cameras, provides an adjustable reticle, and converts sampled pixels to HEX, RGB, and HSL values with matching color names. The application runs locally in the browser without external JavaScript libraries or backend requests.

---

## Key Features

- **Live Camera Sampling**: Reads pixel data from camera frames in real time using the Canvas API.
- **Sampling Precision**: Supports 1-pixel sampling and 5×5 pixel area averaging.
- **Movable Reticle**: Positions the target point across the viewfinder using tap or drag, with double-tap and button recentering.
- **Color Conversion & Naming**: Calculates HEX, RGB, and HSL values with closest color name matching using the CIEDE2000 algorithm.
- **White Balance Calibration**: Provides temperature, tint, and exposure controls, lighting presets, and one-tap neutral surface calibration.
- **Freeze Frame**: Pauses video streaming to inspect pixels on a static frame.
- **Clipboard Copy**: Copies HEX, RGB, or HSL values to the clipboard.
- **Recent Captures**: Stores copied colors in `localStorage` with a clearable history tray.
- **Hardware Controls**: Toggles the device flashlight and switches between available cameras.

---

## How it Works

1. **Grant camera permission**: Allow camera access when prompted by the browser.
2. **Position the reticle**: Tap or drag across the camera view to aim at a surface. Double-tap or press the target button to center it.
3. **Select sampling mode**: Select `Point (1px)` for single-pixel readings or `Smooth (5px)` for area averaging.
4. **Freeze the frame**: Press `Freeze` to pause the camera and inspect colors on the static image.
5. **Copy color values**: Select HEX, RGB, or HSL to copy the value to the clipboard.

---

## Motivation

Identifying colors on a computer screen is straightforward with desktop eyedroppers, but measuring colors from physical objects typically requires guessing in a color picker or taking a photograph and sampling it later in an image editor. ChromaSight removes those intermediate steps by sampling colors from a live device camera feed in the browser, with optional white balance calibration to compensate for ambient lighting.

---

## Getting Started

### Prerequisites

- **Web Browser**: Modern browser with camera support (Chrome, Safari, Firefox, Edge).
- **Secure Context**: Web browsers require HTTPS or `localhost` to access camera hardware.
- **HTTP Server**: Local development server to serve ES modules without CORS restrictions.

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Devilquest/ChromaSight.git
   ```

2. **Navigate to the project root**:
   ```bash
   cd ChromaSight
   ```

3. **Launch a local server**:
   Using Python:
   ```bash
   python -m http.server 8080
   ```
   Or using Node.js:
   ```bash
   npx serve -l 8080
   ```

4. **Access the application**:
   Open a browser and navigate to `http://localhost:8080`.

---

## Architecture & Technologies <a id="architecture-and-technologies"></a>

### Tech Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Markup & Semantics** | HTML5 | Accessible HUD structure and modal dialog markup |
| **Styling & Motion** | Vanilla CSS | Responsive design tokens, viewport units, and micro-interactions |
| **Logic & Engine** | Vanilla JavaScript (ESM) | Canvas image processing, CIEDE2000 color matching, and hardware control |
| **Offline Support** | Web App Manifest | Progressive web application metadata and standalone display mode |

### Project Structure

```text
.
├── css/
│   └── styles.css          Design tokens, responsive layouts, and UI component styling
├── images/
│   └── icon-192.png        Application icon asset
├── js/
│   ├── app.js              Application initialization, event binding, and frame lifecycle
│   ├── calibration.js      White balance color correction, presets, and neutral surface sampling
│   ├── camera.js           MediaDevices stream acquisition and hardware capabilities
│   ├── color-engine.js     Color space conversions, spatial sampling, and CIEDE2000 matching
│   ├── palette.js          Color history management, clipboard operations, and storage
│   └── reticle.js          Viewport pointer tracking, targeting constraints, and recentering
├── index.html              Single-page application layout and accessible HUD markup
└── manifest.json           Progressive Web App configuration and metadata
```

---

## Credits & Contact <a id="credits-and-contact"></a>

### Authors
- **Devilquest** - *Lead Developer* - [@devilquest](https://github.com/devilquest)

### Related Projects
- **[Screen Color Picker](https://github.com/Devilquest/Screen-Color-Picker)**: Desktop utility for sampling colors from the computer screen.

---

## Changelog

### [1.1.1]
- **Fixed**:
  - **Header layout on small screens**: Resolves control collisions and eliminates horizontal scrolling on narrow viewports.

### [1.1.0]
- **Added**:
  - **White balance calibration**: Manual temperature, tint, and exposure sliders, lighting condition presets, and one-tap neutral surface calibration.
  - **Unified settings drawer**: Consolidated drawer containing sampling precision options and calibration controls.
  - **In-app documentation**: Modal dialog detailing viewfinder controls, reticle positioning, and sampling precision modes.
  - **Sampling area frame**: Visual 5×5 pixel bounding box highlighting the active averaging window in Smooth mode.
  - **High-contrast reticle**: Fine hairline center mark with a solid 1px outline in Point mode, plus a dual-contrast outer ring for visibility against any background.
- **Changed**:
  - **Modular architecture**: Codebase reorganization into dedicated modules for camera stream lifecycle, reticle tracking, color space conversion, and calibration.
  - **Immediate readout refresh**: Color readout updates on toggle when switching sampling precision, without requiring reticle movement.
  - **Integer pixel coordinate snapping**: Reticle coordinates snap to integer pixels, preventing antialiasing blur on hairline reticle lines.

### [1.0.1]
- **Changed**:
  - **Viewport notifications**: Relocates floating toast notifications to the viewport bottom to prevent obstructing the camera viewfinder.
  - **Freeze frame terminology**: Replaces color locking wording with camera frame freezing across UI hints, internal documentation, and status feedback.
  - **Application branding**: Harmonizes the title and description to "ChromaSight | Real-World Color Picker" across the web manifest, document metadata, and documentation.

### [1.0.0]
- **Added**: Initial release.
  - **Camera viewfinder**: Real-time canvas pixel sampling.
  - **Sampling precision modes**: Point (1px) and Smooth (5px) radius modes.
  - **Reticle**: Movable reticle, centered via double-tap or the recenter button.
  - **Color format conversion**: HEX, RGB, and HSL color values.
  - **Color name matching**: Identification using the CIEDE2000 algorithm.
  - **Freeze and resume**: Video frame freeze and live scan controls.
  - **Clipboard copy**: One-tap copy for HEX, RGB, and HSL values.
  - **Recent Captures**: Local tray with clear controls.
  - **Camera controls**: Flashlight toggle and camera facing mode switcher.

---

## License

This project is licensed under the [MIT License](LICENSE).

Copyright &copy; 2026 Devilquest.

---

## Donations

**Donations are always greatly appreciated. Thank you for your support!**

<div align="center">
<a href="https://www.buymeacoffee.com/devilquest" target="_blank"><img src="https://i.imgur.com/RHHFQWs.png" alt="Buy Me A Dinosaur"></a>
</div>
