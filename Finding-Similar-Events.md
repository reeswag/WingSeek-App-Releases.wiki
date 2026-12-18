# Finding similar events

Use a reference event to find repeated movement in the same video. For example, inspect several detections of the same branch moving in the wind before labelling them together.

## Prepare the predictions

In [[Advanced Mode|Preferences-and-Performance#advanced-mode]], open **Prediction** and check **Enable similar-event search** before running prediction. Keep `<video_id>_motion_embeddings.npz` with the analysis results. This file stores the information used to compare events.

## Search and inspect

<img src="images/similarity-tools.png" alt="Similarity threshold beside Find similar and Clear similar">

1. Select a detected event with predictions. A skipped period may have no information to compare.
2. Set the **Similarity** threshold and click **Find similar**. Raise the threshold for closer matches or lower it to include more events.
3. Inspect the selected rows before applying a bulk label or deleting anything. The search keeps the current table order and other active filters.
4. Click **Clear similar** to restore the previous view. The similarity column disappears.

<img src="images/similarity-results.png" alt="Review table showing similarity and bat confidence for a reference event and a match">

**Similarity** measures how closely an event resembles the reference event. A close match can still have low bat confidence. Review the footage before giving both events the same label.

If WingSeek reports a missing signature, select an automatically detected event or rerun prediction with search enabled and reopen Review.

---

**Previous** [[Keyboard shortcuts|Review-Keyboard-Shortcuts]] · **Next** [[Review-stage zones|Review-Stage-Zones]]
