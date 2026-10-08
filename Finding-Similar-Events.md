# Finding similar events

<img src="images/review-find-similar-events-controls.png" alt="Review UI similarity threshold and Find similar controls" width="50%">

Similarity search helps locate events with similar visual appearance and motion patterns within the same video. This can speed up reviewing repeated detections, such as moving vegetation.

## Find and review matches

1. Select an event to use as the reference.
2. Set the **Similarity** threshold (the default is `0.80`).
3. Click **Find similar** to filter the Events table to matching events.
4. Review the matches before labelling or deleting them.
5. Click **Clear similar** to remove the similarity filter. Other active filters still apply.

Higher thresholds return closer matches; lower thresholds include a broader range. The similarity column shows an event's similarity to the reference, **not** a bat-confidence score.

> **Requirement:** Prediction must have been run with **Enable similar-event search** enabled. Similarity search does not automatically change labels.

---

**Previous:** [[← Review UI keyboard shortcuts|Review-Keyboard-Shortcuts]] · **Next:** [[Review-stage zones →|Review-Stage-Zones]]
