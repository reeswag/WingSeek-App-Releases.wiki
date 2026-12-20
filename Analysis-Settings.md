# Analysis settings

Select Motion detection, AI prediction or both on Home. WingSeek hides settings for disabled stages. Changing the video source updates Available videos and keeps the values entered in the other modes.

## Single video

Drop one video onto Home, click Browse, or paste its path. A path copied with surrounding double quotes is accepted. WingSeek reads the file in place. Keep it available for Review and export.

## Directory

Choose Input directory to scan a folder. Give recordings distinct names, such as `2026-06-16_Camera01.mp4`. If cameras reuse filenames, assign each recording a unique output ID in CSV mode instead.

## CSV

On Home, select CSV and choose your file under Input CSV. Set Base video directory to the folder that contains the `north` and `south` folders in this example.

WingSeek includes a blank `input.csv` template in the app’s `input` directory. It already contains the `input`, `output` and `start_time` headers. Add one row per recording. You can leave `start_time` blank, as shown in the third row.

| input | output | start_time |
| --- | --- | --- |
| north/part01.mp4 | Camera01 | 21:30:00 |
| north/part02.mp4 | Camera02 | 21:30:03.500 |
| south/part03.mp4 | Camera03 | |

- input is an absolute path or a path relative to the base video directory.
- output is a unique video ID used to name the results folder. Keep this ID stable when reopening results.
- `start_time` is optional. Enter the recording’s start time as `HH:MM`, `HH:MM:SS` or `HH:MM:SS.mmm`. You can leave individual cells blank or omit the column.

The [[Motion Tuner|Motion-Tuner#seeking]] automatically sets the preview clock, Start Time and Seek for each recording. In the example above, Camera01 starts at `21:30:00` and Camera02 at `21:30:03.500`. Camera03 uses elapsed video time because its cell is blank.

In [[Review|Review-Workflow#set-the-clock]], a CSV start time overrides saved or imported times whenever you open Review or reload the events CSV. If the cell is blank or the column is missing, Review uses the saved time or defaults to `00:00:00`. You can set the time later in Review.

The alternative headers `input_path,video_id,start_time` also work. Check the CSV in a text editor if a spreadsheet removes leading zeros or fractional seconds.

## Outputs

Choose a fast, writable Output directory with enough free space. The default is `./output`. Keep the per-video folders together with the batch settings if you move the results. Back up the source recordings separately.

<img src="images/analysis-options.png" alt="Prediction model, dictionary, motion profile, tuner and output options on Home" width="925">

- Archive outputs writes motion crops directly into a per-video `.tar` file. This reduces the number of separate files. Prediction-only runs can archive existing crop folders after prediction.
- Build indexes creates frame indexes after analysis for accurate seeking. The source folder must be writable. You can also [[index videos separately|Running-Analysis#build-an-index]].

## Model

The supplied `configs/bat_detection_model.keras` scores bat, bird, human and other. Use Prediction model → Browse to choose a compatible trained model.

## Annotation dictionary

The dictionary controls the labels offered in Review. Switching dictionaries does not retrain the classifier. The supplied files in `configs` include

- `annotation_dict.json` for bat, bird, human and other.
- `BERS_annotation_dict.json` for in, out, unclear and other.
- `uk_bats.json` for UK bat species.

To create your own, copy a dictionary, edit the label and abbreviation pairs, then select the new file under Annotation dictionary.

```json
{
  "Greater horseshoe bat": "Rfer",
  "Lesser horseshoe bat": "Rhip"
}
```

## Motion profiles

High sensitivity is the default on Home. Choose Medium sensitivity, Low sensitivity or Thermal to change the starting settings for the whole batch. Browse loads a single profile JSON exported by [[Motion Tuner|Motion-Tuner]]. Selecting a dropdown entry clears the file override.

To repeat previously tuned settings, point to the same output directory, enable Use previous settings and choose Current settings. This avoids overriding saved motion parameters with a named profile. Check the camera view before reusing saved regions, masks or zones.

---

**Previous** [[Video Editor|Video-Editor]] · **Next** [[Running analysis|Running-Analysis]]
