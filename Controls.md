# 🎛️ Controls

Studio Cam Controls doesn't hard-code a control list. It asks the camera which controls, ranges, and modes it supports and only shows those.

## What the Brio 100 reports

| Control | Range | Notes |
| --- | --- | --- |
| ☀️ Exposure mode | Auto / Manual | Lock or switch to manual to use the exposure slider |
| ⏱️ Exposure | 5–2500 (0.5–250 ms) | 0.1 ms units. Long exposures lower the frame rate |
| 🎞️ Variable frame rate | On / Off | Lets the camera drop frame rate for longer exposures |
| 📈 Gain | Device range (0–255) | Higher = brighter but noisier |
| 🌡️ Auto white balance | On / Off | |
| 🎨 White balance | 2800–7500 K | Lower = warmer/orange, higher = cooler/blue |
| 🔆 Brightness | Device range | |
| ◐ Contrast | Device range | |
| 🌈 Saturation | Device range | |
| 🔪 Sharpness | Device range | |
| 🌅 Backlight compensation | Device range | Firmware setting, separate from the app's Backlit mode |
| 💡 Anti-flicker | 50 Hz / 60 Hz | Match your mains frequency: 60 Hz in North America |

### Not available on this camera

The app knows how to drive **focus, zoom, hue, and gamma**, but the Brio 100 doesn't advertise them, so they don't appear.

## How settings behave

```mermaid
stateDiagram-v2
    [*] --> Applied: You change a control
    Applied --> Saved: Save look
    Applied --> Overwritten: Another app changes it
    Applied --> Reset: USB reconnect
    Saved --> Applied: Apply look
    Reset --> Applied: Restore at launch / reconnect (optional)
    Overwritten --> Applied: Refresh, then Apply look
```

- These are **hardware settings**, so they stay on the camera while it's plugged in, even after you quit.
- **Unplugging resets them.** Turn on the restore option to reapply the last look on launch and when a reconnection is detected. It's off by default.

## Saved looks

| Action | Result |
| --- | --- |
| **Save** with a new name | Creates a look |
| **Save** with an existing name | Updates that look |
| **Apply** | Discards edits and restores the selected look |
| **Refresh** | Re-reads the camera after another app changed it |

The status line shows whether the camera still matches the selected look. Values the camera changes on its own while in automatic mode don't count as edits.

Looks are stored in macOS `UserDefaults` under `com.altonbr.studiocamcontrols`.

---

⬅️ [Getting Started](Getting-Started) · [Preview Tools](Preview-Tools) ➡️
