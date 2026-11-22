# 🚀 Getting Started

## 1. Build

Brio Studio isn't distributed as a download yet, so you build it yourself. It takes about a minute.

```sh
# One time: install Apple's command line tools
xcode-select --install

# From the repository folder
./build.sh
```

`build.sh` produces two things in `build/`:

| Output | What it is |
| --- | --- |
| `Brio Studio.app` | The app, ad-hoc signed for your Mac |
| `brio-probe` | Command-line diagnostic tool, see [Troubleshooting](Troubleshooting#diagnostics) |

## 2. Open

Open `build/Brio Studio.app` in Finder. You can drag it into **Applications** if you like.

> [!NOTE]
> The app is ad-hoc signed, not notarized. If macOS blocks it the first time, right-click the app, choose **Open**, then confirm.

## 3. Grant camera access

Click **Start preview** and allow Camera access when macOS asks. No microphone permission is needed.

If you clicked **Don't Allow** by mistake, go to **System Settings → Privacy & Security → Camera** and turn on Brio Studio.

## 4. Your first look

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant App as Brio Studio
    participant Cam as Brio 100
    You->>App: Start preview
    App->>Cam: Open video stream
    You->>App: Lock current look
    App->>Cam: Read auto exposure / WB values
    App->>Cam: Switch to manual, write same values back
    Note over App,Cam: Picture stops drifting
    You->>App: Adjust sliders (apply on release)
    App->>Cam: Write new values
    You->>App: Save look "Desk - Daylight"
    App->>App: Store in UserDefaults
```

### Tips

- **Exposure units:** numeric fields use 0.1 ms units, so `100` = 10 ms. The heading shows milliseconds.
- **Sliders** apply when you let go. **Number fields** apply when you press <kbd>Return</kbd>.
- **Greyed-out sliders** mean that control is in automatic mode. Lock the look or switch the mode to manual first.
- **Restore camera defaults** uses the defaults the webcam reports, and asks before it does anything.
- **Stop preview** when you're done, so other apps can use the video stream.

---

⬅️ [Home](Home) · [Controls](Controls) ➡️
