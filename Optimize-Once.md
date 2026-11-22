# ✨ Optimize Once

A one-shot helper that sets exposure and gain so your face hits a target brightness, then stops and locks.

## Using it

1. **Start preview** and face the camera.
2. Pick your **face brightness** with the slider. The default is 60% rendered luma; this is a preference, not a skin-tone standard.
3. Click **Optimize once**. A teal box shows the face being metered.
4. When it finishes, **Save a look** to keep the result.

> [!NOTE]
> Face detection runs locally with Apple Vision. There's no identity recognition, no face templates, no uploads, and no stored face data.

## What happens during a run

```mermaid
flowchart TD
    S([Optimize once]) --> W{One stable face?}
    W -->|No face or several faces| P[⏸️ Pause and wait]
    P --> W
    W -->|Yes| M[Average 3 measurements]
    M --> SN[📸 Snapshot exposure, gain, WB, modes<br/>for Undo]
    SN --> L[Manual exposure on<br/>WB locked at current value]
    L --> CHK{Face at target?}
    CHK -->|Yes| DONE([✅ Optimized and locked])
    CHK -->|Too dark| UP[Raise exposure first<br/>then gain]
    CHK -->|Too bright| DN[Lower gain first<br/>then exposure]
    UP --> WAIT[Wait ≥ 1 s for result]
    DN --> WAIT
    WAIT --> LIM{Limit reached?<br/>45 s · 24 writes ·<br/>repeated reversals}
    LIM -->|No| CHK
    LIM -->|Yes| BEST([↩️ Restore best measured result])
```

## Limits

| Limit | Standard | Backlit mode |
| --- | --- | --- |
| Max exposure | 33.3 ms | 33.3 ms |
| Max gain | 120 | 255 (full hardware range) |
| Run timeout | 45 s | 45 s |
| Max camera writes | 24 | 24 |

The 33.3 ms exposure cap keeps motion smooth at 30 fps. These are heuristic limits, not measured guarantees of image quality.

### Scoring

- The optimizer keeps the **best result it measured** and goes back to it if it hits a limit or keeps overshooting.
- Broad highlight clipping on the face lowers the score.
- A single saturated color channel alone, common with warm skin tones, doesn't make it darken the face.

## Backlit mode

**On by default.** Use it when there's a window or lamp behind you.

| | Backlit on | Backlit off |
| --- | --- | --- |
| Meters | Your face | Your face |
| Gain ceiling | 255 | 120 |
| Background | May blow out | Less likely to blow out |
| Noise | More | Less |

The Backlit checkbox does **not** toggle the camera's firmware backlight-compensation setting. That's a separate control on the [Controls](Controls) page.

## Color

The optimizer only adjusts exposure. White balance stays wherever it was when the run started. If the image looks too yellow, apply a neutral look first, then optimize.

## Stop and undo

| Button | Effect |
| --- | --- |
| **Stop optimizing** | Keeps the settings reached so far |
| **Undo optimization** | Restores exposure, gain, white balance, and modes from before the first change |

The undo snapshot lives in memory. The next run replaces it and quitting loses it. Other settings are never touched.

> [!IMPORTANT]
> This can't fix bad lighting or recover detail beyond the webcam's dynamic range. More light on your face always beats more gain.

---

⬅️ [Preview Tools](Preview-Tools) · [Architecture](Architecture) ➡️
