# Review-stage zones

<img src="images/review-zones-editor-with-drawn-polygons.png" alt="Review-stage Zones editor showing drawn polygons on a video frame" width="1100">

Click **Zones** to filter events by location or update their tracking classification. The editor opens in **ROI mode** for the current video.

## Modes

- **ROI — R:** Show events with motion anywhere inside the drawn region, including tracks that pass through it even if they start and end outside.
- **Origin — O or 0:** Show tracks whose first detected position is inside the region.
- **Stay inside — M:** Show tracks whose detected centres remain inside the region throughout the event.
- **Zonal Tracking — Z:** Update the **tracking** field: **in** for tracks starting outside and ending inside, or **out** for tracks starting inside and ending outside.
- **Line — L:** Within Zonal Tracking mode, draw a line to classify tracks crossing it as **cross**.

ROI, Origin and Stay inside filter the Events table. **Zonal Tracking** updates tracking values, which can then be filtered using the **Tracking** dropdown.

## Draw and edit regions

Click to add polygon points, then press **Space** to complete the shape. Alternatively, drag to draw a rectangle. Drag vertices to adjust a region, or click an edge to insert a vertex.

### Key bindings

| Key | Action |
| --- | --- |
| **R** | ROI mode |
| **O / 0** | Origin mode |
| **M** | Stay-inside mode |
| **Z** | Zonal Tracking mode |
| **L** | Toggle line drawing within Zonal Tracking |
| **Space** | Complete a polygon |
| **C** | Undo the current shape or last completed shape |
| **D** | Restore the original shapes for the active mode |
| **X** | Clear the region filter in ROI, Origin or Stay-inside mode |
| **Q / Enter** | Apply changes |
| **Esc** | Cancel |

Review-stage zones operate on existing detections: they do not crop the video or rerun extraction. Click **Save** to retain updated tracking classifications.

---

**Previous:** [[← Finding similar events|Finding-Similar-Events]]

**Next:** [[Submitting Data →|Submitting-Data]]
