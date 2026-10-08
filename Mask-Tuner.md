# Mask tuner

Use the Mask Tuner before extraction to define which parts of the video are analysed.

## Modes

- **ROI:** Draw a region of interest. WingSeek crops processing to a smaller area, allowing faster processing while ignoring motion outside the ROI. Leave it blank to analyse the full frame.
- **Mask:** Draw areas to exclude from analysis, such as thermal-camera overlays, baked-in timestamps or moving foreground vegetation. This reduces unwanted detections and downstream processing.
- **Zones:** Draw watch zones to classify tracks as entering or leaving an area. Zones support tracking without excluding motion elsewhere. This functionality can also be applied later in the [[Review UI|Review-Stage-Zones]].

## Drawing and editing

Click to add polygon points, then press **Space** to finish the shape. Alternatively, drag over empty space to draw a rectangle. Drag vertices to adjust a shape; click an edge to insert a vertex. Right-click a vertex to remove it, or right-click elsewhere to undo.

## Key bindings

| Key | Action |
| --- | --- |
| **Z** | Cycle between ROI, Mask and Zones |
| **Space** | Complete the current shape |
| **C** | Undo the last point or shape in the active mode |
| **Enter** | Apply selections and continue analysis |
| **Esc** | Cancel analysis |

## Heatmap preview

<img src="images/mask-tuner-heatmap-profile-controls.png" alt="Mask Tuner heatmap profile and sampling controls" width="1100">

Choose a **Heatmap Profile**, adjust the sampling settings and click **Refresh** to reveal areas of frequent motion and help position masks.

---

**Previous:** [[← Running analysis|Running-Analysis]]

**Next:** [[Motion tuner →|Motion-Tuner]]
