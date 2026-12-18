# Running analysis

## Start a run

1. Check the input list, output directory and enabled stages on **Home**. The analysis uses the configured inputs. Selecting rows in **Available videos** is for Review and indexing. Use Single video or a shorter CSV to limit an analysis.
2. Choose a motion profile. Enable **Mask tuner** to define regions and **Motion tuner** to check detections. Turn both off for an unattended run with your chosen settings.
3. Click **Run analysis**. If both tuners are enabled, confirm masks for all recordings first, then confirm motion settings. Cancelling tuning stops the batch before processing starts.

## Read the progress display

<img src="images/progress.png" alt="Motion detection showing processed frames, estimated time, FPS, tracks and the Output Log" width="925">

Each active recording has a progress bar. Motion detection reports frames, processing speed in frames per second (FPS) and tracks. Prediction reports progress through the crops. The ETA appears once there is enough timing information. A track is a candidate event, so the count can include background movement.

The overall bar counts finished videos. With [[multiple workers|Preferences-and-Performance#batch-processing]], videos can be at different stages. Each video goes through motion detection before prediction when both stages are enabled. Finished rows disappear as workers take the next recording.

Check **Output Log** for failed filenames and stage messages before starting Review. Use **Cancel** to stop a run and wait for the current operation to finish before restarting.

## Build an index

A frame index helps Review seek accurately, particularly for variable-frame-rate recordings. Choose one of these routes.

- **Before or after analysis** — Select recordings in **Available videos** and click **Build index**. With no selection, Home indexes all listed videos. Home uses **Max workers** and logs failures while continuing with other files.
- **During setup** — Enable **Build indexes** to run indexing after the chosen stages.
- **In Review** — Accept the combined prompt for missing indexes when frame rates vary or cannot be determined. You can also use **Build Index** in the playback controls.

WingSeek writes a file ending in `.wingseek_frame_index.json` beside each source video. Leave it there. Valid indexes are reused and stale ones can be rebuilt. In Review, stopping a batch index build lets the current video finish.

---

**Previous** [[Analysis settings|Analysis-Settings]] · **Next** [[Mask Tuner|Mask-Tuner]]
