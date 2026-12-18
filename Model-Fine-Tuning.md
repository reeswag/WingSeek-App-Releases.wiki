# Model fine-tuning

Advanced users only. Fine-tuning adapts the supplied model to your footage. Consider it if WingSeek regularly misclassifies objects such as moths or gives low scores to confirmed bat flights.

If a flight has no motion track, check the [[mask|Mask-Tuner]] and [[motion settings|Motion-Tuner]] first. Fine-tuning only affects how WingSeek scores detections.

## 1. Prepare labelled crops

A crop is the region of a video frame extracted around a detected object. A single flight can yield multiple crops across successive frames.

1. Set aside a few complete recordings for testing. Exclude them from training.
2. [[Label events in Review|Event-Labelling-and-Saving]], then choose Export → Export crops. Exclude unlabelled events. For a broad training set, leave both confidence limits off.
3. Make a training copy of the exported crops. Sort the images into two folders.

| Folder | What to include |
| --- | --- |
| `crops/bat/` | Confirmed bats from different flights, distances and lighting conditions. |
| `crops/other/` | Confirmed non-bat examples, especially objects WingSeek often mistakes for bats. |

Both folders must contain images. Keep any track subfolders inside them. WingSeek skips separate folders such as `bird` and `human`, so copy any examples you want to use from those folders into `other`. Leave out uncertain images and near-duplicates.

### Target false positives

A high Minimum bat confidence threshold is particularly useful for finding images that confuse the model. Select events you’ve confirmed contain no bats, then open Export → Export crops. Under Bat confidence per frame, enable Minimum and set a high threshold. This keeps the individual frames the model scored most strongly as bats.

Check the exported crops before adding them to `other`. Turn Minimum off again when exporting a broader mix of examples.

## 2. Run fine-tuning

In Preferences, enable Show advanced workflow tabs and open Training.

| Field | What to select |
| --- | --- |
| Crop directory | The `crops` folder containing both `bat` and `other`. |
| Base model | `configs/bat_detection_model.keras` |
| Output directory | A new folder for this run. |
| Output model | A new `.keras` file, such as `finetuned_bat_head.keras`. Keep the original model intact. |

Keep the default settings for your first run. Click Run Fine-tuning and check the Output Log for the number of usable images in each folder. When training finishes, click Open Output Folder.

<img src="images/training-settings.png" alt="Training tab showing the input and output paths, default settings and Run Fine-tuning button" width="972">

## 3. Compare the models

1. Analyse the recordings you set aside with the original model.
2. On Home, use Prediction model → Browse to select the new model. Repeat the analysis with the same motion settings and a different output directory.
3. In Review, use the same filters for both runs. Compare missed bat flights and false alarms. To switch back, select the original model on Home.

Test on whole recordings because images from the same flight can appear in both training and validation. This can make validation results look better than performance on new footage.

## Settings reference

Change one setting at a time so you can tell what helped.

### Input Shape

| Setting | Default | When to change it |
| --- | --- | --- |
| Image height and Image width | 64 × 64 pixels | Change the crop dimensions only if another base model requires a different size. |
| Channels | 1 | Use 1 for greyscale or 3 for colour, as required by the model. The supplied model uses 1 even for colour footage. |
| Minimum crop side | 10 pixels | WingSeek skips crops with either side below this size. Lower it to retain small, recognisable bats. Set it to 0 to disable the check. |

### Training Settings

An epoch is one pass through the training images. Validation uses images held back from training to measure progress. A lower validation loss means the predictions better match the labels.

| Setting | Default | What it does and when to adjust it |
| --- | --- | --- |
| Batch size | 32 | Images processed together per update. Reduce this if memory runs low. |
| Total epochs | 10 | Maximum passes across all training phases. Increase only if validation loss is still falling at the end. |
| Validation split | 0.2 | Reserves 20% of crops for validation. Increase if you need more validation examples. Zero disables validation, early stopping and threshold calibration. |
| Early stop patience | 5 | Passes allowed without improvement. Reduce to stop sooner or increase if progress often pauses before improving. |
| Early stop min delta | 0 | Minimum drop in validation loss that counts as progress. Raise slightly if tiny improvements keep training running. |
| Bat weight | 1 | WingSeek balances the two groups automatically. Increase cautiously if the model misses bats. Return towards 1 if false alarms increase. |
| Seed | 1234 | Controls random choices such as the validation split. Keep it fixed for comparisons. Change it to test a different split. |

### Advanced training controls

The head is the final layer that scores each image. Earlier layers recognise visual features. Unfreezing allows these layers to change during training. WingSeek keeps all four prediction classes while learning to distinguish bats from other objects.

| Setting | Default | What it does and when to adjust it |
| --- | --- | --- |
| Unfreeze | `none` | Trains only the head. Try `last_n` if this gives little improvement on separate recordings. Reserve `all` for large, varied datasets. |
| Unfreeze last N | 20 | Number of final layers allowed to change with `last_n`. Reduce to preserve more of the original model. |
| Head epochs | 0 | Initial passes training only the head before unfreezing other layers. Try a few for a gradual start. Keep below Total epochs. Ignored with `none`. |
| Head LR | 0.0001 | Learning rate, or adjustment size, during the initial head phase. Lower it if validation loss jumps during that phase. |
| Fine-tune LR | 0.00001 | Starting learning rate for the main phase, including when Unfreeze is `none`. Lower it if validation loss repeatedly spikes. |
| Train batch norm | Off | Lets unfrozen layers update how they scale internal values. Leave off for small batches. Consider enabling only for large datasets from substantially different cameras. |

### Threshold Calibration

WingSeek uses validation crops to suggest a cut-off for bat detections. Precision measures how many flagged images actually contain bats. Recall measures how many genuine bat images the model finds.

| Setting | Default | What it does and when to adjust it |
| --- | --- | --- |
| Strategy | `fbeta` | Balances precision and recall. Choose `precision_constrained` or `recall_constrained` if you need a minimum target. |
| F-beta | 2 | Favours finding bats. Use 1 for equal weighting or a positive value below 1 to favour fewer false alarms. |
| Target precision | Blank | For `precision_constrained`, enter the minimum fraction of flagged images that should contain bats, from 0 to 1. |
| Target recall | Blank | For `recall_constrained`, enter the minimum fraction of genuine bat images to find, from 0 to 1. |

If the target is unattainable, WingSeek logs a warning and gives precision and recall equal weight. Check the suggested cut-off on complete events in Review.

## Training reports

- `finetune_summary.json` lists model paths, image counts and the suggested threshold, when available.
- `training_history.csv` shows progress by epoch. Check `val_loss` for validation loss.
- With validation enabled, `validation_metrics.csv` reports missed bat images (`fn_bat`) and false alarms (`fp_bat`). Use `validation_predictions.csv` to inspect individual results.

---

**Previous** [[Review-stage zones|Review-Stage-Zones]] · **Next** [[Updates and diagnostics|Updates-and-Diagnostics]]
