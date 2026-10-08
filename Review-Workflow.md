# Review workflow

Use this workflow when opening a processed video in the Review UI.

## Set the video start time

Where the real-world start time of a video is known, enter it to convert video-relative detection times into clock times. This makes it easier to compare events with acoustic recorders or other cameras.

> **First-time prompt:** When opening a video for the first time, you may be asked to set its start time to `00:00:00`. Click **Yes** if the actual start time is unknown.

<img src="images/review-video-start-time-confirmation-dialog.png" alt="Review UI prompt to set the video start time" width="364">

Alternatively, click **Start Time** to enter the actual start time. All event clock times will then be adjusted accordingly.

<img src="images/review-export-start-time-and-zones-buttons.png" alt="Review UI buttons for Export, Start Time and Zones" width="322">

## Review skipped periods

By default, motion detection skips periods of extreme motion, such as camera movement, dramatic focus changes or sudden changes in lighting. The threshold can be adjusted in **Motion Tuner → Advanced → Max Objects per Frame**.

Skipped periods are automatically flagged with the **Skipped** label for manual review. Click **Yes** to open these segments and check that no events of interest were missed.

<img src="images/review-skipped-motion-periods-dialog.png" alt="Prompt to review skipped periods of excessive motion" width="502">

Once reviewed, either **Delete** or relabel these events as appropriate.

## Review the remaining detections

The Events table initially contains all detections from the motion pipeline.

### Filter events and inspect tracks

Adjust the confidence filter to show detections above your chosen threshold.

<img src="images/review-event-filter-and-confidence-threshold.png" alt="Review UI tracking, label and confidence filtering controls" width="572">

Selecting one or more events displays a visualisation of the associated tracks.

<img src="images/review-selected-event-track-overlays.png" alt="Selected event tracks overlaid on the Review UI video" width="1100">

### Playback modes

Adjust the playback controls to suit the review task.

<img src="images/review-playback-and-display-controls.png" alt="Review UI playback and display options" width="1100">

- **Autoplay:** Events play in order. When off, playback stops at the end of each event.
- **Continuous:** Playback starts at the selected event and continues until paused or another event is selected.

### Display options

- **BBoxes:** Show detection bounding-box overlays.
- **Real Time:** Show a real-time clock overlay.
- **Smooth:** Display higher-quality video at a minor performance cost.

### Build an index for variable-frame-rate video

Thermal video is often recorded with a variable frame rate (VFR). To keep detected events aligned with the correct points in the video, click **Build Index**. This only needs to be done once per video. A warning appears automatically on launch if VFR video is detected.

<img src="images/review-build-video-index-control.png" alt="Review UI Build Index button and Indexed checkbox" width="179">

---

**Previous:** [[← Review UI overview|Reviewing-Detections]] · **Next:** [[Event labelling and saving →|Event-Labelling-and-Saving]]
