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
- Minimum Object Size — Rejects detections below the selected area. Increase it to exclude tiny noise. Decrease it to retain smaller animals.
- Maximum Object Size — Rejects detections above the selected area. Lower it to exclude large moving objects. Select None to disable either size limit.
- Tracking Distance — Controls how far an object can move between detections while remaining linked to the same track. Larger values accommodate faster movement but can incorrectly join nearby objects.
- Tracking Responsiveness — Controls how quickly tracks follow changes in direction. Low produces smoother tracks. High follows abrupt movement more closely.
- RapidScan Skip Factor — Controls frame skipping during periods without detected motion. Higher settings can speed up processing but may miss brief events. 0 disables RapidScan.
- Playback Speed — Changes preview speed only. It does not affect extraction.

The Basic and Advanced controls stay in sync. For example, changing Sensitivity on the Basic tab immediately updates the variance threshold on the Advanced tab.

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

- Start Time — Enter the clock time at which the video began, such as `21:30:00`. This lets the tuner display and seek using real clock times. It does not trim the video or change where extraction begins.
- Seek — Jump to a specific point in the preview. Without a Start Time, enter elapsed video time, such as `00:05:00` for five minutes in. With a Start Time set, enter the corresponding clock time, such as `21:35:00`. The preview pauses at the selected position. Press Space to resume playback.

Both accept `HH:MM`, `HH:MM:SS`, or `HH:MM:SS.mmm`.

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
