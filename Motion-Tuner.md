# Motion tuner

Use the Motion Tuner to preview detections and adjust motion settings before extraction.

<img src="images/motion-tuner-basic-settings-and-video-preview.png" alt="Motion Tuner Basic settings alongside the video preview" width="1100">

## Sensitivity profiles

Select a starting profile from the **Basic** tab:

- **High sensitivity:** Detects subtler movement, but may produce more unwanted detections.
- **Medium sensitivity:** Provides a balance between sensitivity and noise rejection.
- **Low sensitivity:** Uses stricter detection and stronger noise reduction, but may miss small or faint objects.
- **Thermal:** Provides settings for thermal footage, including a threshold favouring brighter moving objects. Adjust it to suit your camera and recording.

### Basic tab controls

- **Sensitivity:** Controls how readily movement is detected. High captures subtler movement; Low rejects more background variation.
- **Noise Reduction:** Removes small speckles from detections. Higher settings reduce noise but may also remove small or distant animals.
- **Minimum Object Size:** Rejects detections below the selected area. Increase it to exclude tiny noise; decrease it to retain smaller animals.
- **Maximum Object Size:** Rejects detections above the selected area. Lower it to exclude large moving objects. Select **None** to disable either size limit.
- **Tracking Distance:** Controls how far an object can move between detections while remaining linked to the same track. Larger values accommodate faster movement but can incorrectly join nearby objects.
- **Tracking Responsiveness:** Controls how quickly tracks follow changes in direction. Low produces smoother tracks; High follows abrupt movement more closely.
- **RapidScan Skip Factor:** Controls frame skipping during periods without detected motion. Higher settings can speed up processing but may miss brief events. **0** disables RapidScan.
- **Playback Speed:** Changes preview speed only; it does not affect extraction.

Watch the preview to check that bats are detected and tracked consistently. The Basic controls allow quick adjustments to sensitivity, object size, noise reduction and tracking.

## Key bindings

| Key | Action |
| --- | --- |
| **Space** | Pause/resume preview |
| **Z / X** | Seek backward/forward 1 second |
| **A / S** | Seek backward/forward 60 seconds |
| **Enter** | Apply settings and continue analysis |
| **Esc** | Cancel analysis |

## Seeking

<img src="images/motion-tuner-start-time-and-seek-controls.png" alt="Motion Tuner start time, seek and playback controls" width="722">

- **Start Time:** Enter the clock time at which the video began, such as `21:30:00`. This lets the tuner display and seek using real clock times; it does not trim the video or change where extraction begins.
- **Seek:** Jump to a specific point in the preview. Without a Start Time, enter elapsed video time, such as `00:05:00` for five minutes in. With a Start Time set, enter the corresponding clock time, such as `21:35:00`. The preview pauses at the selected position; press **Space** to resume playback.

Both accept `HH:MM`, `HH:MM:SS`, or `HH:MM:SS.mmm`.

## Video tab

Adjust the image used for motion detection:

- **Exposure:** Brighten or darken the image.
- **Contrast:** Adjust overall contrast.
- **Gamma:** Adjust midtone brightness.
- **CLAHE Contrast Boost:** Enhance local contrast.
- **Hotter Motion Threshold:** Restrict detection to brighter moving pixels; set to **0** to disable. This setting is applied by default in the Thermal Profile and should be used with hot-white colour profiles where bats are brighter than their background.

<img src="images/motion-tuner-video-enhancement-settings.png" alt="Motion Tuner video enhancement settings" width="300">

## Advanced tab

The **Advanced** tab exposes detailed detection and tracking parameters. Use **Save Profile** to retain custom settings in the app, or **Export Profile** to export the current profile as a JSON file for reuse, including through **Load custom motion profile** on the main page.

**Playback Speed** changes preview speed only; it does not affect extraction.

<img src="images/motion-tuner-advanced-detection-settings.png" alt="Motion Tuner Advanced detection and tracking settings" width="300">

---

**Previous:** [[← Mask tuner|Mask-Tuner]]

**Next:** [[Review UI overview →|Reviewing-Detections]]
