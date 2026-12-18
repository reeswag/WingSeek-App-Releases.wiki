# Preferences and performance

Open **Preferences** in the main window. The example shows the Light theme at scale 1.

<img src="images/appearance-workers.png" alt="Appearance and Batch Processing with one worker selected" width="650">

## Appearance

- **Theme** offers Light and Dark. Review uses the selected theme when it opens.
- **UI Scale** ranges from 0.75 to 2. The default is 1 (100%). Scroll down to reach controls on a smaller display.
- Review opens at 80% of the main scale, subject to its own 60–200% limits. Use the bottom-right **−** and **+** buttons to adjust Review independently.

## Batch Processing

**Max workers** controls how many videos Home can process at once for Directory and CSV batches. It also applies to Home frame indexing. The default of **1** processes videos in sequence. The maximum is **8**.

Try two workers on a representative batch and compare the total time with one worker. Additional workers share memory, the video drive and any available GPU. Reduce the count if processing slows down or memory runs low. A single recording uses one worker.

The CPU edition works without an NVIDIA GPU. In a compatible CUDA build, the automatic decoder can use NVIDIA hardware for supported footage. The Apple Silicon prediction build includes Metal support. Check the Output Log for the backend used on your system.

## Advanced Mode

Select **Show advanced workflow tabs** to reveal these tools.

| Tab | When to use it |
| --- | --- |
| Motion Extraction | Adjust detailed extraction settings, including video decoding, for a specialised workflow. |
| Prediction | Configure prediction outputs and enable similar-event search. |
| Data Annotation | Set Review launch filters, open event data, prepare labelled crops or generate clips. |
| Training | Fine-tune a model from labelled examples. Save it separately and test it before choosing it on Home. |

<img src="images/tabs.png" alt="All seven tabs visible in Advanced Mode" width="665">

**Apply to tabs** on Home copies shared choices to the relevant workflow tabs. Check the destination paths before running an advanced task.

### Prepare labelled crops

Save your [[Review annotations|Event-Labelling-and-Saving]] first. In **Data Annotation**, set the analysis directory, then choose the **Batch Annotator** output directory, dictionary and default label. Use **Exclude default label** to omit those examples. Click **Run Batch Annotator**.

The annotator can read loose crops and per-video archives. It uses `motion_labels.csv` if present, otherwise it reads `review_events_<video_id>.csv` and skips recycled and skipped events. Keep the motion log alongside the annotations so frames can be matched to events.

For the folder layout and training steps, see [[Model fine-tuning|Model-Fine-Tuning]].

## Resetting inputs

**Reset All Inputs** clears saved paths and recent file lists. Save a configuration first if you will need those paths again. For application checks and logs, see [[Updates and diagnostics|Updates-and-Diagnostics]].

---

**Previous** [[Initial setup|Getting-Started]] · **Next** [[Basic workflow|Basic-Workflow]]
