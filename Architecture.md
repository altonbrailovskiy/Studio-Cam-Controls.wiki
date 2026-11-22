# 🏗️ Architecture

About 820 lines of Objective-C, no third-party code.

## Source map

```mermaid
flowchart TB
    subgraph App["🖥️ Studio Cam Controls.app"]
        main["main.m<br/>AppKit UI · presets · preview · optimizer loop"]
        cam["Camera.m<br/>UVC descriptor parsing · control requests"]
        pt["PreviewTools.m<br/>histogram · clipping mask · preset matching"]
        opt["Optimizer.m<br/>face meter · exposure/gain steps · scoring"]
        main --> cam
        main --> pt
        main --> opt
    end
    subgraph CLI["🧰 brio-probe"]
        probe["probe.m<br/>JSON dump · self-test"]
        probe --> cam2["Camera.m"]
    end
    subgraph Tools["🛠️ Dev tools"]
        icon["icon.m<br/>renders AppIcon PNGs"]
    end
    subgraph Tests["🧪 Tests"]
        t1["PreviewToolsTests.m"] --> pt
        t2["OptimizerTests.m"] --> opt
    end
```

| File | Lines | Responsibility |
| --- | ---: | --- |
| `Sources/main.m` | 455 | Window, controls UI, presets, AVFoundation preview, optimizer run loop |
| `Sources/Camera.m` | 110 | Finds the Brio over IOKit, parses UVC descriptors, sends bounded GET/SET requests |
| `Sources/PreviewTools.m` | 59 | Frame analysis, warning overlay, `PresetMatches()` |
| `Sources/Optimizer.m` | 43 | `MeasureFace()`, `ExposureAdjustment…()`, `ExposureScore()` |
| `Sources/probe.m` | 24 | Read-only diagnostics and the hardware roundtrip test |
| `Sources/icon.m` | 26 | Generates the app icon images |

### Build and packaging files

| File | Purpose |
| --- | --- |
| `build.sh` | Builds the app and `brio-probe` in local, `--sandbox`, `--release`, or `--appstore` mode |
| `notarize.sh` | Notarizes, staples, and zips a `--release` build |
| `Info.plist` | Bundle ID `com.altonbr.studiocamcontrols`, version, category, camera usage text |
| `Entitlements/StudioCamControls-AppStore.entitlements` | App Sandbox, camera, and USB for the App Store |
| `Entitlements/StudioCamControls-DeveloperID.entitlements` | Camera access under the hardened runtime |
| `Assets/PrivacyInfo.xcprivacy` | Privacy manifest: no tracking or collected data |
| `PRIVACY.md` | Privacy policy linked from the App Store listing |

See [Building and Releasing](Building-and-Releasing) for how these fit together.

## Settings storage

Saved looks and preferences live in `UserDefaults` for `com.altonbr.studiocamcontrols`. On first launch, the app copies looks from the earlier IDs `com.altonbr.briostudio` and `local.brio.studio`, without overwriting anything already saved. In the sandboxed App Store build, settings live in the app's container instead.

## Threading

```mermaid
flowchart LR
    MQ["Main queue<br/>UI and state"] -->|serialized| USB["studio.brio.usb<br/>all camera I/O"]
    VQ["studio.brio.video<br/>capture frames"] --> AQ["studio.brio.analysis<br/>histogram · face meter<br/>≤ 5 Hz"]
    AQ --> MQ
    USB --> MQ
```

Every USB request goes through one serial queue, so the app never sends two control transfers at once.

## Talking to the camera

```mermaid
sequenceDiagram
    participant C as Camera.m
    participant K as IOKit
    participant B as Brio 100
    C->>K: Match USB device 046d:094c
    K-->>C: IOUSBDeviceInterface
    C->>B: Read configuration descriptor
    B-->>C: Camera terminal + processing unit IDs, control bitmaps
    loop For each supported control
        C->>B: GET_MIN / GET_MAX / GET_RES / GET_DEF / GET_CUR
        B-->>C: Range, step, default, current
    end
    C->>B: SET_CUR (class request 0x21)
    B-->>C: Done
```

The app uses USB class requests alongside Apple's own UVC driver. It never seizes the device or detaches the driver, which is why preview and control work at the same time.

## References

- [IOUSBDeviceInterface182 · Apple Developer](https://developer.apple.com/documentation/iokit/iousbdeviceinterface182)
- [USB Video Class 1.5 document set · USB-IF](https://www.usb.org/document-library/video-class-v15-document-set)
- [VNDetectFaceRectanglesRequest · Apple Developer](https://developer.apple.com/documentation/vision/vndetectfacerectanglesrequest)

---

⬅️ [Optimize Once](Optimize-Once) · [Building and Releasing](Building-and-Releasing) ➡️
