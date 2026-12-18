# Troubleshooting

## The video is missing or says manual review only

Check the source mode and output directory on Home, then click **Refresh**. For CSV inputs, check the base video directory and output ID. Reuse the ID from the original run. If the source opens but there are no results, check **Output Log** for a failed or cancelled stage.

If you moved the recording, point Review to the original file when prompted. A short exported clip cannot supply the frame positions from a full recording.

## The event table is empty or too short

1. Select **All videos** if applicable. Clear the label checks, tracking selection and similarity search.
2. Set confidence and **Frames** to zero. A launch filter can also be set in **Data Annotation → Event Review UI**.
3. If the paused preview says **Zonal Filter applied**, open **Zones** and press **X** in the filter mode.
4. If the event is still absent, inspect the source using **Cont**. Check skipped periods, masks and sensitivity before rerunning extraction. Choose a separate output directory for a comparison run.

## Predictions are missing

Check that **AI prediction** ran with a valid model and that the video produced motion crops. A recording with no retained events can have an empty predictions table. If a prediction-only Single video run cannot find a crop folder but the crops are archived, use **Prediction → Batch** in [[Advanced Mode|Preferences-and-Performance#advanced-mode]] and choose the parent analysis directory. Check which recordings it contains before starting.

## Playback and detections drift apart

Check that you opened the same recording used for extraction. Build a [[frame index|Running-Analysis#build-an-index]] and check that the source folder is writable. If the boxes align but the displayed clock is wrong, check **Start Time** and any `start_time` value in your input CSV.

## A decode warning appears

Review warns when a video’s `log.txt` records a decode error. Inspect that file and the batch `processing_log.csv` for the skipped range and the frame where decoding resumed. WingSeek tries to recover within five seconds. If it cannot resume, detections may be incomplete beyond the reported gap. Inspect the original footage and try a known-good copy before relying on the results.

## A batch slows down or stops

Check disk space, the output folder and the last filename in **Output Log**. Reduce **Preferences → Max workers** to 1 and retry one recording in a fresh output directory. If the same stage fails across recordings, run [[packaged diagnostics|Updates-and-Diagnostics#diagnose-a-problem]].

## A merge loses audio

Standardising incompatible inputs creates a video-only MP4. Keep the originals and cancel the conversion prompt if audio is essential. You can analyse the originals separately with a [[CSV batch|Analysis-Settings#csv]].

## The update check fails

Run **Preferences → Test GitHub connection (online)**. Check the reported cause before retrying. A successful offline diagnostic does not test access to GitHub. See [[Updates and diagnostics|Updates-and-Diagnostics]].

---

**Previous** [[Updates and diagnostics|Updates-and-Diagnostics]] · **Next** [[Submitting data|Submitting-Data]]
