# Review-stage zones

<img src="images/zone-editor.png" alt="Zone Editor showing a magenta region of interest, two yellow tracking zones under the eaves and a diagonal cyan line on the right" width="1100">

Click **Zones** to filter events by location or update their tracking classification. It starts in **ROI** for a new filter or reopens the applied filter mode. The opening colour key identifies the active filter, tracking zones, lines and any source ROI or exclusions.

In this example, the **magenta rectangle** marks the region of interest and the **yellow polygons** mark two tracking zones under the eaves. WingSeek classifies tracks that cross the **cyan line** on the right as **cross**.

## Modes

- **ROI — R** — Show events with motion anywhere inside the drawn region, including tracks that pass through it even if they start and end outside.
- **Origin — O or 0** — Show tracks whose first detected position is inside the region.
- **Stay inside — M** — Show tracks whose detected centres remain inside the region throughout the event.
- **Zonal Tracking — Z** — Update the **tracking** field. Use **in** for tracks starting outside and ending inside, or **out** for tracks starting inside and ending outside.
- **Line — L** — Press **L** from any mode and drag a line to classify tracks crossing it as **cross**.

ROI, Origin and Stay inside filter the Events table. **Zonal Tracking** updates tracking values, which can then be filtered using the **Tracking** dropdown.

## Draw and edit regions

Click to add polygon points, then press **Space** to complete the shape. Alternatively, drag to draw a rectangle. Drag vertices to adjust a region, or click an edge to insert a vertex.

## Key bindings

| Key | Action |
| --- | --- |
| **R** | ROI mode |
| **O / 0** | Origin mode |
| **M** | Stay-inside mode |
| **Z** | Zonal Tracking mode |
| **L** | Enter Line mode directly, then press again to return to Zonal Tracking |
| **Space** | Complete a polygon |
| **C** | Undo the current shape or last completed shape |
| **D** | Restore the original shapes for the active mode |
| **X** | Clear the region filter in ROI, Origin or Stay-inside mode |
| **Q / Enter** | Apply changes |
| **Esc** | Cancel |

After applying a filter, pause the preview and look for **Zonal Filter applied**. The message disappears during playback and is omitted from exported clips. Reopen **Zones** and press **X** in a filter mode to remove the filter.

Review-stage zones work on existing detections. They cannot recover motion excluded by the [[Mask Tuner|Mask-Tuner]]. Click **Save** to retain updated tracking classifications.

---

**Previous** [[Finding similar events|Finding-Similar-Events]] · **Next** [[Model fine-tuning|Model-Fine-Tuning]]
