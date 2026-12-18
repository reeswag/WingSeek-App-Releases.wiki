# Exporting results

## Choose events

Tick the boxes beside individual events, or highlight several rows and click **Check selected**. **Checked events take priority.** If none are checked, WingSeek uses the selected rows. Click **Clear checked** before switching to a different selection.

<img src="images/review-checks.png" alt="Check selected, Uncheck selected and Clear checked">

Set **Buffer (s)** to include footage either side of the event. Verify the start time before adding a clock overlay. Click **Export**, confirm the event count and click **Set Output Folder…** to choose a destination.

<img src="images/export-dialog.png" alt="Export dialog with annotated clips and crops selected">

## Clips and audio

- **Clips** creates video segments. **Annotate clips** adds detection overlays and **Overlay real time** displays the clock on the video.
- **Merge clips** joins exported segments. Keep it off if you need separate video files.
- **Extract audio (.wav)** writes audio where available.

## Crops and track GIFs

Exporting labelled crops can be useful if you plan to [[fine-tune the model|Model-Fine-Tuning]] later. Check the labels before using the crops for training.

Select **Export crops** and click **OK**. Choose the labels to include. Unlabelled events require a separate tick.

<img src="images/crop-dialog.png" alt="Crop export with unlabelled events included, ten-pixel size limit and optional per-frame confidence limits">

- By default WingSeek skips crops with either side below 10 pixels. Reduce or disable this limit to keep smaller objects.
- **Minimum** and **Maximum** apply to each frame’s bat score, even if the event passed a different Review threshold. Both endpoints are included. With either limit active, crops without a frame score are skipped. Leave both off to avoid filtering by score.
- Enable **Export sequences into track folders** to organise frames by track and make **Export track GIFs** available. The same confidence limits apply to GIF frames.

## Check the results

When the export finishes, WingSeek shows how many files it exported for each type of media. Use **Open output folder** to inspect the files. Check the log for skipped crops or missing scores.

<img src="images/export-complete.png" alt="Confirmation showing one annotated clip and ten exported crops">

A typical export of clips and crops has the following folder structure.

```text
clips/
├── events_with_output_paths.csv
├── crops/
│   └── unlabelled/
│       └── <frame>_<track>_Camera01.png
└── Camera01/
    ├── events_with_output_paths.csv
    ├── Camera01_clip_0_2m54s.mp4
    ├── Camera01_start.png
    ├── Camera01_dark_point.png
    └── data/
        ├── all_events_Camera01.csv
        ├── motion_log_Camera01.csv
        └── Camera01_sequence_predictions.csv
```

Each crop filename includes the frame number, track ID and video ID. The combined and per-video `events_with_output_paths.csv` files link selected events to clips, including labels, tracking, notes and times. The two reference images show the start and a point about three quarters through the video, when available. The latter is not a measurement of the darkest frame.

## Reopen an export

Keep the `data` folder intact. **Load** its `all_events_<video_id>.csv` in Review to recover the full event table, including annotations outside the export selection. The motion log contains frame-level detections and bounding boxes. The sequence predictions file is included when available.

**Keep the original source video.** Review still needs it for playback and subsequent exports. If it has moved, point WingSeek to its new location.

---

**Previous** [[Event labelling and saving|Event-Labelling-and-Saving]] · **Next** [[Keyboard shortcuts|Review-Keyboard-Shortcuts]]
