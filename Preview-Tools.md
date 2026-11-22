# 🖼️ Preview Tools

These tools only affect the preview inside Studio Cam Controls. They never change what Zoom, FaceTime, or other apps receive.

## Exposure warnings

| Overlay | Means | Threshold |
| --- | --- | --- |
| 🟥 Red stripes | Near-clipped highlights | Any RGB channel `>= 250/255` |
| 🟦 Blue stripes | Near-crushed shadows | Luma `<= 8/255` |

> [!TIP]
> Bright lamps and dark objects will always trigger these. What matters is whether your **face** has stripes. The whole-frame percentages don't measure face exposure.

The warnings come from the rendered video, not the sensor's RAW data.

## Histogram

```mermaid
xychart-beta
    title "Example histogram: well-exposed face, dark room"
    x-axis ["Shadows", " ", " ", "Mids", " ", " ", "Highlights"]
    y-axis "Pixels (sqrt scale)" 0 --> 10
    bar [7, 5, 4, 6, 8, 3, 1]
```

- 64 brightness bins, dark on the left, bright on the right
- Square-root height scaling, so small peaks stay visible
- Updates up to five times per second

## Before / after compare

```mermaid
flowchart LR
    A[📸 Capture before] --> B[Change settings]
    B --> C[🔀 Compare]
    C --> D["Left half: frozen before<br/>Right half: live now"]
    D -->|try again| E[📸 Recapture]
    E --> B
```

- The reference frame is 640 pixels wide and kept in memory only
- Stopping the preview clears it
- Nothing is saved to disk

---

⬅️ [Controls](Controls) · [Optimize Once](Optimize-Once) ➡️
