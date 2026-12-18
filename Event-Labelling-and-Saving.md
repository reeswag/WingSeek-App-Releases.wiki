# Event labelling and saving

## Choose the target

Pause playback and turn **Autoplay** off when you need to control exactly which tracks receive a label.

| To label | Select |
| --- | --- |
| One track | Click its trail or individual event row. Even in a buffered group, that track becomes the sole target for **Label**, number shortcuts and **Backspace**. |
| A whole group | Click the collapsed group header. Playback starts at the buffered beginning. |
| Several events | Select the rows together in the table. Check the highlighted rows before applying a label. |

During Autoplay, labelling can affect tracks visible in the current frame. Export checkboxes are independent of the labelling selection.

## Apply a label and add notes

<img src="images/review-labels.png" alt="Editable label field and event editing, saving and export controls" width="1065">

Choose a label from the [[annotation dictionary|Analysis-Settings#annotation-dictionary]] or type a custom label. Click **Label**. The [[number shortcuts|Review-Keyboard-Shortcuts]] assign common classes directly. To clear a label, focus the event table and press **Backspace**.

Double-click the **notes** cell to add context, such as a possible exit point or an uncertain identification. Press Enter to finish editing. If a row disappears after labelling, check the **Label** filter.

## Correct the event list

- **New** adds a manual event at the current playback frame. Use it for activity you spotted between automatic detections. The minimum frame filter keeps manual events.
- **Delete** moves the selection to the **Recycle Bin**. Open the bin to restore an event.
- **Undo** reverses the previous supported edit.

## Save and resume

Click **Save** regularly. In a standard analysis, each video has a `review_events_<video_id>.csv` in its analysis folder. **Save As** lets you choose a CSV destination. Saving retains annotations hidden by filters. Saving selected videos back to a shared Review CSV preserves other videos already in that file.

To resume, reopen the same analysis or click **Load** and choose the saved CSV. Keep the original videos available. For clips and a portable copy of event data, use [[Export|Exporting-Results]].

---

**Previous** [[Review workflow|Review-Workflow]] · **Next** [[Exporting results|Exporting-Results]]
