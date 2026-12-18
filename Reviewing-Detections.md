# Open Review

When the run finishes, check the **Completed** status and the Output Log. Motion detection alone is enough to inspect tracks. AI prediction adds confidence scores.

<img src="images/complete.png" alt="Completed motion extraction with both progress bars at 100%" width="925">

## Choose videos

1. Check that Home points to the original recordings and the analysis output directory.
2. Click **Refresh** under **Available videos**. Select one or more recordings.
3. Click **Review selected** or **Open review**. Both respect the selection. The Output Log reports startup progress for large sessions.

<img src="images/available.png" alt="A recording highlighted above Refresh, Open motion grid, Build index and Review selected" width="925">

Without a selection, **Open review** uses the configured analysis folder. A recording marked **manual review only** can be inspected and annotated without automatic detections. **Open motion grid** requires an HTML grid generated during prediction.

## Find your way around

<img src="images/review-window.png" alt="A selected event in the table on the left and its highlighted trail in the video on the right" width="1200">

- **Left panel** — Filter events at the top, click a row to inspect its track and use the controls below the table to check rows for export, choose a video or find similar events.
- **Right panel** — Watch the source video. The controls below it adjust playback, display, start time and zones. The last row contains labelling, saving and export actions.
- **Divider** — Drag to widen the table, or double-click the divider to hide and restore the panel. Double-click the video for fullscreen. Use the bottom-right scale buttons if controls are hard to read.

The table shows video IDs when multiple videos are visible, tracking when a non-deleted event has a tracking value, and similarity during a search. Click a column heading to sort. Labelling preserves the sort order.

---

**Previous** [[Motion Tuner|Motion-Tuner]] · **Next** [[Review workflow|Review-Workflow]]
