<div align="center">

# 🎥 Studio Cam Controls

**Native macOS camera controls for the Logitech Brio 100**

<sub>Formerly Brio Studio · Not affiliated with or endorsed by Logitech</sub>

![macOS 14+](https://img.shields.io/badge/macOS-14%2B-000000?style=for-the-badge&logo=apple&logoColor=white)
![Objective-C](https://img.shields.io/badge/Objective--C-AppKit-438EFF?style=for-the-badge&logo=apple&logoColor=white)
![USB UVC](https://img.shields.io/badge/USB-UVC%201.5-2E7D32?style=for-the-badge&logo=usb&logoColor=white)
![No network](https://img.shields.io/badge/Network-none-555555?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-F5A623?style=for-the-badge)

[![Buy Me a Beer](https://img.shields.io/badge/Buy%20Me%20a%20Beer-%F0%9F%8D%BA-F5A623?style=for-the-badge&logo=buymeacoffee&logoColor=1F1F1F&labelColor=F5A623)](https://www.buymeacoffee.com/alton_br)

</div>

---

## At a glance

| | |
| --- | --- |
| 🎯 **Device** | Logitech Brio 100, USB `046d:094c` |
| 💻 **Platform** | macOS 14 Sonoma or later |
| 📦 **Dependencies** | None. Apple frameworks only |
| 🔒 **Privacy** | No network access, no recording, no images saved to disk. See the [privacy policy](https://github.com/altonbrailovskiy/Studio-Cam-Controls/blob/main/PRIVACY.md) |
| 🆔 **Bundle ID** | `com.altonbr.studiocamcontrols` |
| ⚙️ **What it changes** | Real hardware settings on the webcam, not a filter or virtual camera |
| 🧪 **Tests** | Preview analysis, preset matching, and optimizer logic |

## Wiki pages

| Page | What's inside |
| --- | --- |
| 🚀 [Getting Started](Getting-Started) | Build, open, grant camera access, first look |
| 🎛️ [Controls](Controls) | Every control the Brio reports, with ranges |
| 🖼️ [Preview Tools](Preview-Tools) | Clipping warnings, histogram, before/after compare |
| ✨ [Optimize Once](Optimize-Once) | Face-metered auto exposure, step by step |
| 🏗️ [Architecture](Architecture) | How the source files fit together |
| 📦 [Building and Releasing](Building-and-Releasing) | Build modes, notarizing, and the Mac App Store |
| 🩺 [Troubleshooting](Troubleshooting) | Fixes for the common problems |

---

## How it works

```mermaid
flowchart LR
    U([You]) --> UI["Studio Cam Controls window<br/>AppKit"]
    UI -->|live frames| AV["AVFoundation<br/>preview"]
    UI -->|read / write controls| C["Camera.m<br/>IOKit UVC requests"]
    C <-->|USB control transfers| B[("Logitech Brio 100")]
    B -->|video stream| AV
    AV --> PT["PreviewTools<br/>histogram + clipping"]
    AV --> V["Apple Vision<br/>face rectangle"]
    V --> O["Optimizer<br/>exposure + gain"]
    O -->|bounded writes| C
    UI <--> P[("UserDefaults<br/>saved looks")]
```

Settings are written straight to the camera's firmware over USB. Other apps such as Zoom, FaceTime, or OBS see the adjusted camera, but they can also overwrite your settings.

---

## The everyday workflow

```mermaid
flowchart TD
    A[▶️ Start preview] --> B[🔒 Lock current look]
    B --> C{Happy with it?}
    C -->|No, tune by hand| D[🎛️ Adjust exposure, gain,<br/>white balance]
    C -->|No, let it help| E[✨ Optimize once]
    D --> F[💾 Save a named look]
    E --> F
    C -->|Yes| F
    F --> G[🔁 Re-apply after reconnecting<br/>or turn on restore at launch]
```

---

## Feature map

```mermaid
mindmap
  root((Studio Cam Controls))
    Hardware controls
      Exposure 0.5–250 ms
      Gain
      White balance 2800–7500 K
      Brightness, contrast, saturation, sharpness
      Backlight compensation
      50/60 Hz anti-flicker
    Saved looks
      Named presets
      Modified-state indicator
      Optional restore on launch and reconnect
    Preview tools
      Red/blue clipping stripes
      64-bin luma histogram
      Before/after split compare
    Optimize once
      Face metering with Vision
      Backlit mode
      Undo optimization
    Diagnostics
      brio-probe JSON
      Hardware self-test
```

---

## Privacy at a glance

| ✅ Does | ❌ Never does |
| --- | --- |
| Shows a local live preview | Records or saves video or images |
| Detects a face rectangle locally to meter brightness | Recognizes identity or stores face data |
| Stores saved looks in `UserDefaults` (`com.altonbr.studiocamcontrols`) | Makes network requests |
| Asks for Camera permission | Asks for microphone permission |
| Talks to the camera through Apple's driver | Seizes the device or detaches Apple's driver |

---

<div align="center">

MIT licensed · Made by [@altonbrailovskiy](https://github.com/altonbrailovskiy) · [Repository](https://github.com/altonbrailovskiy/Studio-Cam-Controls)

</div>
