# Analysis settings

<img src="images/analysis-settings-overview.png" alt="WingSeek analysis settings overview" width="993">

## Input modes

### Directory mode

Analyse all videos in a folder in sequence. By default, this is the `input` folder.

Make sure each video has a unique filename and avoid spaces in filenames:

- **Recommended:** `Date_CameraNo.mp4`
- **Avoid:** `video 1.mp4`

### CSV mode

The default `input` folder contains `input.csv`, which can specify a custom list of video files. Provide:

- **`input`:** The absolute path to a source video.
- **`output`:** The desired unique video identifier (`UniqueVideo`).

CSV mode is useful when batch-analysing videos across multiple drives or folders nested under different parent directories.

### Single video mode

Analyse a single video. Select **Browse** to choose the file, or paste its absolute path directly into the input field. Both motion detection and AI analysis will be applied only to that file.

## Outputs

The processing pipeline generates an output folder containing detection data. By default, this is the `output` folder next to the application.

<img src="images/analysis-output-directory-field.png" alt="Analysis output directory field" width="987">

Make sure the output directory:

- Has sufficient free space.
- Is located on a sufficiently fast drive so file writing does not slow down processing.
- Is preferably **not** formatted as exFAT. Recommended file systems are:
  - **macOS:** APFS
  - **Windows:** NTFS
  - **Linux:** ext4

### Archive outputs

**Archive Outputs** is enabled by default on the main interface.

<img src="images/archive-outputs-toggle.png" alt="Archive Outputs toggle" width="136">

This setting compresses detection outputs into a `.tar` archive to make processing and copying detections to backup drives faster.

## Model

The default bat classifier model is located in the `configs` directory and is loaded automatically.

<img src="images/classifier-model-and-annotation-dictionary-paths.png" alt="Classifier model path and annotation dictionary selectors" width="969">

## Annotation dictionary

The annotation dictionary determines the default labels available in the Review UI. The following options are supplied in the `configs` folder:

- **`annotation_dict.json`:** Classes the model has been trained to detect: **Bat**, **Bird**, **Human** and **Other**.
- **`BERS_annotation_dict.json`:** Bat emergence/re-entry survey labels: **in**, **out**, **unclear** and **other**.
- **`uk_bats.json`:** Bat species potentially relevant to UK-based survey work.

### Create a custom dictionary

You can create custom `.json` lists by copying and editing one of the existing files. Each entry is a pair mapping a full label to a shorter acronym. For example:

```json
{
  "Greater horseshoe bat": "Rfer",
  "Lesser horseshoe bat": "Rhip"
}
```

## Motion profiles

<img src="images/custom-motion-profile-selector.png" alt="Custom motion profile selector" width="970">

Motion settings can be supplied directly via a `.json` file. **These settings apply to every video in the analysis batch.** Profiles can be exported from the [[Motion Tuner|Motion-Tuner]], which is enabled by default.

---

**Previous:** [[← Basic workflow|Basic-Workflow]]

**Next:** [[Running analysis →|Running-Analysis]]
