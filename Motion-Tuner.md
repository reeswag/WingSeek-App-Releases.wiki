# Motion tuner

Enable Motion tuner on Home to preview detections before extraction. Start with High sensitivity and find a known flight. If the preview picks up too much background movement, select the flight and use Auto Tune on the Basic tab. Check the result during both the flight and a quiet period before continuing.

<img src="images/motion-basic.png" alt="Basic tab with High sensitivity selected, the Auto Tune button and a detection in both preview panes" width="1100">

## Sensitivity profiles

Choose a starting profile on Home or change it on the Basic tab. On Home, Browse loads a custom JSON profile. To reuse a previous run’s motion parameters, choose Current settings, enable Use previous settings and select the same output directory. See [[Analysis settings|Analysis-Settings]] for details.

- High sensitivity — Detects subtler movement, but may produce more unwanted detections.
- Medium sensitivity — Provides a balance between sensitivity and noise rejection.
- Low sensitivity — Uses stricter detection and stronger noise reduction, but may miss small or faint objects.
- Thermal — A starting point for thermal footage. The optional Hotter Motion Threshold is off by default.

### Basic tab controls

- Sensitivity — Controls how readily movement is detected. High captures subtler movement. Low rejects more background variation.
- Noise Reduction — Removes small speckles from detections. Higher settings reduce noise but may also remove small or distant animals.
- Process in Greyscale — Uses brightness to detect movement.
- Minimum Object Size — Rejects detections below the selected area. Increase it to exclude tiny noise. Decrease it to retain smaller animals.
- Maximum Object Size — Rejects detections above the selected area. Lower it to exclude large moving objects. Select None to disable either size limit.
- Tracking Distance — Controls how far an object can move between detections while remaining linked to the same track. Larger values accommodate faster movement but can incorrectly join nearby objects.
- Tracking Responsiveness — Controls how quickly tracks follow changes in direction. Low produces smoother tracks. High follows abrupt movement more closely.
- RapidScan Skip Factor — Controls frame skipping during periods without detected motion. Higher settings can speed up processing but may miss brief events. 0 disables RapidScan.
- Playback Speed — Changes preview speed only. It does not affect extraction.

The Basic and Advanced controls stay in sync. For example, changing Sensitivity on the Basic tab immediately updates the variance threshold on the Advanced tab.

## Greyscale processing

Process in Greyscale is on by default on the Basic tab. Leave it on for infrared and monochrome thermal footage. Processing time varies by recording but expect a ~30% speedup vs colour processing.

For thermal video with a colour palette, try turning Process in Greyscale off. Colour processing can help distinguish a bat from a background of similar brightness when their colours differ. Compare the same flight in both modes before choosing. If you have enabled video adjustments, WingSeek still uses brightness alone for motion detection.

This setting applies to the preview, Auto Tune and motion extraction. Saved footage keeps its original colours.

## Auto Tune

Auto Tune adjusts Sensitivity (variance threshold) and Noise Reduction (kernel size). It keeps your object size limits, tracking settings, mask and video adjustments. Depending on the recording, it can recommend either higher or lower sensitivity.

### Select reference tracks

1. Play a section where a bat is visible. If it has no track box, adjust the starting settings until the tuner detects it.
2. Click the track box in either preview pane. Playback pauses and the selected track is highlighted. WingSeek follows the track forwards for up to five seconds, so you can select it as it appears.
3. Add other examples if needed. Try including a faint or distant bat as well as an obvious flight. Selections stay in place when you seek to another part of the recording.
4. Click Auto Tune on the Basic tab. You can cancel while it measures the background and checks your selections.

<img src="images/motion-references.png" alt="Two reference tracks selected. The current track is outlined in turquoise in both preview panes." width="1100">

The count on the Basic tab includes selections from other points in the recording. In this example, two tracks are selected and only the second is visible at the paused frame.

Click a selected track again to remove it, or use Clear last or Clear all.

What counts as retained? Each selected track must still be detected at the clicked frame and cover at least 80% of its original duration within the one-second window centred on that click. For example, if a track was visible for 0.50 seconds in that window, the new settings must retain at least 0.40 seconds. A gap bridged by the same track counts towards its duration. Overlapping selections must match distinct tracks.

Without references, click Auto Tune and confirm that you want to continue. WingSeek checks the same settings for background noise but cannot verify that a particular flight remains detectable.

<img src="images/motion-auto-progress.png" alt="Auto Tune measuring background noise and displaying the kernel, variance and section being tested" width="440">

### Review the recommendation

Every successful run shows Current and Recommended values side by side, even if they match. Both columns use the same four samples from your recording.

<img src="images/motion-auto-results.png" alt="Auto Tune recommends variance 12 and kernel 7. Both selected tracks were retained. Noise remains because stronger filtering could miss small or distant bats." width="490">

| Result | How to read it |
| --- | --- |
| Variance | Lower values detect subtler changes, which can also increase unwanted detections. |
| Kernel | Larger values remove more speckling but may also remove small or distant bats. |
| Background noise | Average weighted noise across the samples. Persistent jitter counts more than short, unconfirmed detections. |
| Speckled frames | Percentage of sampled frames with excessive scattered foreground pixels outside the masked areas. |
| Reference tracks | Shown only when you select tracks. For example, 3/3 retained means all three met the duration and clicked-frame checks. |

Choose Apply settings to update the preview or Keep current settings to leave it unchanged. Closing the dialog also keeps the current settings. After applying, replay a known flight and inspect a quiet section. Click Continue when you are ready to accept the settings for this recording.

### Warnings

- Small or distant bats may be missed appears when variance exceeds 14 or the kernel exceeds 7. Check faint targets carefully.
- `Some background noise remains` means Auto Tune could not reduce noise to the target level within the limits it uses to avoid missing small or distant bats. The recommended settings still retain every selected reference track. Check the preview for unwanted detections before continuing.
- Auto Tune could not finish leaves your settings unchanged. If the message mentions reference tracks, check your selections and try again.

## Key bindings

These shortcuts apply when the video preview has focus.

| Key | Action |
| --- | --- |
| Space | Pause or resume playback |
| ← or Z | Back 1 second |
| → or X | Forward 1 second |
| ↓ or A | Back 1 minute |
| ↑ or S | Forward 1 minute |
| Shift + ← | Back 1 frame |
| Shift + → | Forward 1 frame |
| Enter | Accept settings and continue |
| Esc | Cancel analysis |

Seeking while paused updates the displayed frame and keeps playback paused. If a slider or input field has focus, the arrows control that field. Single-frame shortcuts are available in the standard tuner only.

## Seeking

<img src="images/motion-seek.png" alt="Motion Tuner start time, seek and playback controls" width="722">

Click Seek to jump to a frame. The dialog opens at the time of the displayed frame.

If the recording has a `start_time` in the [[input CSV|Analysis-Settings#csv]], the tuner sets the preview clock and fills in Start Time automatically. Seek uses the camera’s clock straight away. If the cell is blank or the column is missing, Seek uses elapsed video time until you set Start Time. Each recording starts with its own settings.

Both dialogs have separate Hours, Minutes, Seconds and Milliseconds fields. Type a value or use ↑ and ↓ to adjust it. Press Tab to move to the next field. Leave Milliseconds at `000` for whole seconds.

- Enter or OK accepts the time and returns to the tuner. Extraction does not start.
- Esc or Cancel closes the dialog without changing the time or cancelling analysis.
- After a seek, the preview stays paused. Press Space to resume playback.

### Seek by elapsed time

Without a start time, enter the time since the beginning of the video. For example, to jump five minutes and 320 milliseconds into the recording, enter `00:05:00.320`.

<img src="images/motion-seek-elapsed.png" alt="Elapsed video time with 00 hours, 05 minutes, 00 seconds and 320 milliseconds" width="375">

### Set the recording start time

Click Start Time to enter or adjust the recording’s start time. In this example, the camera started at `21:30:00`. Changes apply only to the current preview. They do not change the input CSV, the clock in Review or where extraction begins. To keep a correction for future runs, edit the recording’s `start_time` in the CSV.

<img src="images/motion-start-time.png" alt="Recording start time set to 21 hours, 30 minutes, 00 seconds and 000 milliseconds" width="375">

### Seek by clock time

With a start time from the CSV or the Start Time dialog, click Seek to enter a recording clock time. To reach the same frame as in the elapsed time example, enter `21:35:00.320`.

<img src="images/motion-seek-clock.png" alt="Recording clock time set to 21 hours, 35 minutes, 00 seconds and 320 milliseconds" width="375">

## Video tab

These controls adjust the image used for motion detection.

- Exposure — Brighten or darken the image.
- Contrast — Adjust overall contrast.
- Gamma — Adjust midtone brightness.
- CLAHE Contrast Boost — Enhance local contrast.
- Hotter Motion Threshold — Leave this at 0 (Off) for normal motion detection. On white-hot footage, where bats appear brighter than the background, you can raise it to keep only pixels that brighten by at least the chosen number of levels between frames. Check the preview to make sure faint bats are still detected.

<img src="images/motion-video.png" alt="Motion Tuner video enhancement settings" width="300">

## Advanced tab

Use Max Objects / Frame to control when excessive simultaneous motion triggers a skipped period. Check those periods later in Review. Track Persistence affects how long a track survives a gap between detections. Use Save Profile to retain custom settings in the app, or Export Profile to export the current profile as a JSON file for reuse through Home → Motion profile → Browse.

<img src="images/motion-advanced.png" alt="Motion Tuner Advanced detection and tracking settings" width="300">

## Confirm a batch

When both tuners are enabled, WingSeek finishes all masks before opening the Motion Tuner. Extraction starts after tuning is complete. Cancelling tuning stops the batch before extraction starts.

Click Continue to accept this recording’s settings. Apply to all replaces the motion settings for every video, including those already tuned, while preserving each video’s mask. Confirm with OK to skip the remaining motion windows. Cancel in the confirmation dialog returns to editing.

---

Previous [[Mask Tuner|Mask-Tuner]] · Next [[Review overview|Reviewing-Detections]]
