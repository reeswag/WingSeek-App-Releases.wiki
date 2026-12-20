# Review workflow

## Set the clock

If a recording has no start time, the clock starts at `00:00:00` and shows elapsed time.

1. Click Start Time below the video.
2. Choose the Video ID. The fields show the recording’s current start time.
3. Enter the hours, minutes, seconds and milliseconds. Use the ↑ and ↓ keys to adjust a value and Tab to move to the next field.
4. Click OK or press Enter to save. Press Esc to cancel.

<img src="images/start-time.png" alt="Review Start Time dialog for MVI_0030 with Hours set to 21, Minutes to 30, Seconds to 00 and Milliseconds to 000">

In this example, the camera started at `21:30:00`. An event 2 minutes 54 seconds into the recording appears at `21:32:54`.

Use Apply to all video IDs only if the cameras started together. To synchronise cameras from a shared event, choose All videos, select one corresponding event per recording and click Align events. This adjusts the video start times to give those events the same clock time.

A populated [[CSV start_time|Analysis-Settings#csv]] overrides manual edits at the next launch or events CSV reload. Update that CSV to keep a correction. The table and real-time overlays show whole seconds. WingSeek retains finer timing for sorting and export calculations.

## Check skipped periods first

WingSeek prompts once per session if extraction skipped periods in any loaded recording. Choose Yes to inspect them across all videos, or No to keep the current view. These rows initially carry the skipped label and remain available through confidence and frame filtering.

- Excessive motion can follow a lighting change or camera movement. Check the original footage around the gap. The [[Motion Tuner|Motion-Tuner]] setting Max Objects / Frame controls the trigger.
- Decode errors mean some source frames could not be read. The warning identifies the video log. Check whether decoding resumed and treat the gap as incomplete coverage. See [[Troubleshooting]].

Use New for an observation you need to record manually. Return to the remaining events by clearing the skipped label filter.

## Narrow the table

<img src="images/review-filters.png" alt="Review filters for tracking, label, minimum bat confidence, scoring metric and event length">

| Control | How to use it |
| --- | --- |
| Tracking | Restrict the view to a tracking classification, for example out. |
| Label | Tick one or more labels, including Unlabelled. The closed menu shows only the first checked label. Clear all checks to include every label. |
| Confidence | Enter a minimum from 0 to 1. Start at 0 to include low-scoring events. Increase it to prioritise likely bats. |
| Metric | top averages the highest-scoring 20% of frames, using at least three when available. max uses the highest score, mean the average and med the median. |
| Frames | Set the minimum number of distinct detected frames per event. Gaps and playback buffers do not count. Zero disables this limit. Manual tracks remain visible at any minimum length. |

Use [[Review-stage zones|Review-Stage-Zones]] to narrow the list by location or assign tracking values. The filters work together. Lower either numeric threshold to bring hidden events back. Check Visible Events and Duration above the table to see how much footage remains.

### Set launch filters

For a large survey, enable [[Advanced Mode|Preferences-and-Performance#advanced-mode]] and open Data Annotation → Event Review UI. Set Minimum bat confidence, Confidence metric and Minimum event length (frames) before opening Review from either Home or Data Annotation. These saved settings reduce the number of events loaded initially. You can change them again inside Review.

<img src="images/launch-filters.png" alt="Data Annotation launch settings for the review buffer, confidence and minimum event length" width="900">

## Inspect a track

Click an event row to see its trail on the video. Follow the arrow to check the direction of movement, then step through the frames to identify what moved before assigning a label.

<img src="images/review-track.png" alt="A yellow trail curves down and right from the red detection box under the eaves">

## Playback and display

<img src="images/review-playback.png" alt="Seek bar, buffer, speed, playback, indexing, time and zone controls" width="1066">

- Buffer (s) adds context before and after the event. With Autoplay off, selecting an individual row or trail jumps to its first frame. You can still scrub back into the buffer.
- Autoplay plays visible events in order. Overlapping buffered windows count once per video in Duration. Turn it off to stop after each event and count each window separately.
- Cont allows playback and seeking across the full recording. Prev Event and Next Event move between events. Use the left and right arrow keys for single frames.
- BBoxes shows detection boxes. BBox Shift offsets box lookup by frames. Check the [[frame index|Running-Analysis#build-an-index]] first if alignment drifts.
- Real time shows the clock. Smooth improves preview quality. Brightness and Contrast adjust the display only.
- Double-click the video to enter fullscreen. Double-click again or press Esc to restore the layout. Playback and shortcuts continue in fullscreen.

---

**Previous** [[Review overview|Reviewing-Detections]] · **Next** [[Event labelling and saving|Event-Labelling-and-Saving]]
