# Exporting results

## Select events to export

Tick the checkboxes beside events to include them in an export. To tick several events together, select their rows and click **Check selected**.

**Checked events take priority.** If none are checked, **Export** uses the selected event rows instead.

## Export options

<img src="images/review-export-options-dialog.png" alt="Review UI export options dialog for clips and crops" width="50%">

Click **Export**, choose an output folder and select the required outputs:

- **Clips:** Export video segments around the events.
- **Annotate clips:** Include detection overlays.
- **Overlay real time:** Include the event's clock time.
- **Merge clips:** Combine exported clips into one video.
- **Extract audio (.wav):** Export audio where available.
- **Export crops:** Export event crops organised by label.

The **Buffer (s)** setting adds context before and after each event.

## CSV outputs

When exporting clips, WingSeek creates `events_with_output_paths.csv`, containing the selected events' labels, tracking classifications, notes, video-relative times, event clock times and exported clip filenames and paths.

A combined CSV is saved in the output folder, with a separate CSV in each video's subfolder.

### Per-video data folder

For each included video, a `data` subfolder also contains:

- `all_events_<video_id>.csv` — The full Review event table, including current annotations, not just events selected for export.
- `motion_log_<video_id>.csv` — Original frame-level motion detections and bounding-box data.
- `<video_id>_sequence_predictions.csv` — Prediction results, where available.
- `<video_id>_start.png` — A frame from the beginning of the video, useful for checking the camera view and visible timestamps.
- `<video_id>_dark_point.png` — A frame approximately 75% through the video, useful for comparing lighting and camera conditions later in the recording. Despite its name, it is not automatically selected as the darkest frame.

### Reopen exported detections

Keep the `data` folder intact to reopen the detections and annotations in the Review UI without the original analysis output folder. Use **Load** to open `all_events_<video_id>.csv`.

> **Keep the source video:** The original video is still required for playback and further exports. Exported clips do not replace it. If the source video has moved, you must supply its location again.

<img src="images/exported-clips-and-analysis-data-folder.png" alt="Folder containing exported video clips, screenshots and data" width="50%">

---

**Previous:** [[← Event labelling and saving|Event-Labelling-and-Saving]] · **Next:** [[Review UI keyboard shortcuts →|Review-Keyboard-Shortcuts]]
