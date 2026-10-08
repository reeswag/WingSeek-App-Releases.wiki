# Running analysis

## Start processing

Once the input and output directories are set, click the analysis button to begin.

<img src="images/run-pipeline-button.png" alt="Run Pipeline button" width="119">

## Monitor progress

Videos are processed in sequence. Two progress bars are provided:

- **Current video (top):** Shows the number of detected events (**Tracks**) and estimated time remaining (**ETA**).
- **Overall batch (bottom):** Shows the estimated time remaining for the entire batch.

The **Output Log** provides more detailed information from the backend analysis and can help diagnose processing errors.

<img src="images/analysis-processing-progress-and-output-log.png" alt="Analysis progress indicators and processing output log" width="1002">

## Tune settings before processing

By default, both **Mask Tuner** and **Motion Tuner** are enabled.

<img src="images/pipeline-mask-and-motion-tuner-options.png" alt="Mask Tuner and Motion Tuner pipeline toggles" width="692">

These options allow motion detection to be adjusted for each video **before** processing begins. See [[Mask tuner|Mask-Tuner]] and [[Motion tuner|Motion-Tuner]] for details.

---

**Previous:** [[← Analysis settings|Analysis-Settings]]

**Next:** [[Mask tuner →|Mask-Tuner]]
