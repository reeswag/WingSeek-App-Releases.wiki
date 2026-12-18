# Mask tuner

Use the Mask Tuner before extraction to define which parts of the video are analysed.

## Modes

- **ROI** — Draw a region of interest. WingSeek crops processing to a smaller area, allowing faster processing while ignoring motion outside the ROI. Leave it blank to analyse the full frame.
- **Mask** — Draw areas to exclude from analysis, such as thermal-camera overlays, baked-in timestamps or moving foreground vegetation. This reduces unwanted detections and downstream processing.
- **Zones** — Draw watch zones to classify tracks as entering or leaving an area. Zones support tracking without excluding motion elsewhere. This functionality can also be applied later in the [[Review UI|Review-Stage-Zones]].

## Drawing and editing

Click to add polygon points, then press **Space** to finish the shape. Alternatively, drag over empty space to draw a rectangle. Drag vertices to adjust a shape. Click an edge to insert a vertex. Right-click a vertex to remove it, or right-click elsewhere to undo.

## Key bindings

| Key | Action |
| --- | --- |
| **Z** | Cycle between ROI, Mask and Zones |
| **Space** | Complete the current shape |
| **C** | Undo the last point or shape in the active mode |
| **Enter** | Apply selections and continue analysis |
| **Esc** | Cancel analysis |

## Heatmap preview

<img src="images/mask-heatmap.png" alt="Mask Tuner heatmap profile and sampling controls" width="1100">

Choose a **Heatmap Profile** to preview where movement occurs. **Off** keeps the current preview and disables sampling. Set **Start s** to the first sampling time in seconds, **Samples** to the number of points to check and **Window s** to the length of each sample. Click **Refresh** after changing these values.

In this example, WingSeek sampled ten two-second windows from the recording. Inspect the highlighted areas before masking them. A frequently used flight path can also produce a strong response.

## Confirm a batch

**Continue** accepts this video. **Apply to all** copies the current ROI, exclusions, watch zones and selected heatmap profile to the entire batch, including earlier videos. Polygons scale to each frame size. Use this only when the cameras share the same view.

Choose **OK** to skip the remaining mask windows or **Cancel** in the confirmation dialog to keep editing. If enabled, Motion Tuner follows once every mask is ready.

---

**Previous** [[Running analysis|Running-Analysis]] · **Next** [[Motion Tuner|Motion-Tuner]]
