# 🩺 Troubleshooting

## Common problems

| Symptom | Fix |
| --- | --- |
| 🔌 "Brio 100 is not connected" | Plug it in, then click **Reconnect** |
| 🚫 USB access unavailable | Quit other camera-control apps (Logi Options+, Camo, etc.), then **Reconnect** |
| 🔄 Settings gone after replugging | Click **Reconnect**, then **Apply** your look. Or turn on restore at launch/reconnect |
| ⬛ Preview is black or says permission denied | **System Settings → Privacy & Security → Camera**, turn on Studio Cam Controls |
| 🛑 macOS won't open the app | Right-click the app → **Open** → confirm (local builds are ad-hoc signed) |
| 🔐 Camera access asked again after updating | Expected once after the rename to Studio Cam Controls. Click **Allow** |
| 🗂️ Saved looks missing in the App Store or `--sandbox` build | Sandboxed builds keep settings separately. Save your looks again there |
| ✍️ Signing or upload error | See [Building and Releasing](Building-and-Releasing#signing-and-upload-errors) |
| 🎚️ Exposure, gain, or temperature slider greyed out | That control is in automatic mode. Click **Lock current look** |
| 🐢 Choppy video | Exposure is too long. Keep it at or under 33.3 ms (`333`), or add light |
| 🌫️ Grainy image | Gain is high. Lower gain, add light, or turn off Backlit mode |
| 🎥 Another app can't use the camera | Click **Stop preview** in Studio Cam Controls |
| ↩️ Another app changed my settings | Click **Refresh**, then **Apply** your look |

## Diagnostics

> [!IMPORTANT]
> Quit Studio Cam Controls first. Only one control connection can own the USB device.

```sh
# Read every control's range and current value as JSON
./build/brio-probe
```

```sh
# Hardware round-trip test
./build/brio-probe --self-test
```

The self-test briefly switches exposure and white balance to manual, writes their current values back, restores their modes, nudges brightness by one, and puts it back.

> [!WARNING]
> `--self-test` changes hardware settings for a moment. Don't interrupt it.

## Running the tests

```sh
# Optimizer logic
xcrun clang -fobjc-arc Sources/Optimizer.m Tests/OptimizerTests.m \
  -framework Foundation -framework CoreGraphics \
  -o build/optimizer-tests && ./build/optimizer-tests

# Preview analysis and preset matching
xcrun clang -fobjc-arc Sources/PreviewTools.m Tests/PreviewToolsTests.m \
  -framework Cocoa \
  -o build/preview-tests && ./build/preview-tests
```

Each prints a `PASS:` line on success.

## Known untested

- ⚠️ Automatic restoration after a **physical** unplug/replug hasn't been tested on hardware yet.

---

⬅️ [Building and Releasing](Building-and-Releasing) · [Home](Home) 🏠
