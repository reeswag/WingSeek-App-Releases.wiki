# Event labelling and saving

## Apply labels

<img src="images/review-event-label-selection-controls.png" alt="Review UI event label dropdown and Label button" width="271">

Select an event, choose a label from the dropdown and click **Label**. Available labels come from the selected [[annotation dictionary|Analysis-Settings#annotation-dictionary]], but you can also type a custom label into the field.

For bulk labelling, turn **Autoplay** off, select multiple events and apply a label.

During Autoplay, labelling can apply to the tracks visible in the current frame.

## Remove or add events

<img src="images/review-event-edit-and-annotation-save-controls.png" alt="Review UI Delete, Recycle Bin, New, Undo, Save and Load controls" width="750">

- **Delete:** Move selected events to the Recycle Bin, hiding them from the main table. They can be restored later.
- **New:** Add an event at the current playback frame to record activity observed manually.
- **Undo:** Reverse the previous annotation change.

## Save annotations

Click **Save** regularly to retain labels, notes and event-time changes. Per-video annotations are saved as `review_events_<video_id>.csv` files in the analysis folders.

**Save As** also lets you save the current annotation table to a chosen CSV location. Saving includes all events, including those hidden by active filters.

---

**Previous:** [[← Review workflow|Review-Workflow]] · **Next:** [[Exporting results →|Exporting-Results]]
