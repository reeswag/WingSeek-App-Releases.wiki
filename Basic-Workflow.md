# Basic workflow

<img src="images/stages.png" alt="Motion detection and AI prediction enabled on Home" width="285">

1. **Motion detection** finds movement and links detections across frames into tracks. The resulting events tell you where and when to look. The optional tuners control the area searched and the sensitivity.
2. **AI prediction** scores the image crops from those tracks. The bundled model distinguishes bat, bird, human and other. A higher bat confidence, on a scale from 0 to 1, gives you a reason to inspect an event. A faint or distant bat can still receive a low score.
3. **Review** plays events against the original video. Confirm what you see, add notes, save your annotations and export the relevant clips.

## Which stages should I run?

| Goal | Home settings |
| --- | --- |
| Analyse a new recording | Enable both stages and click **Run analysis**. |
| Inspect motion without classification | Enable only **Motion detection**. Review the tracks without a bat-confidence threshold. |
| Try another model | Reuse the existing motion crops and select **AI prediction** only. For archived batches, use the batch output folder. |
| Continue reviewing | Point Home to the same inputs and analysis directory, select the recording and click **Review selected**. |

Try a short representative recording before a large batch. Inspect several low-scoring events and the original footage to check for missed activity. Changing a Review filter cannot recover movement that extraction never recorded.

---

**Previous** [[Preferences and performance|Preferences-and-Performance]] · **Next** [[Video Editor|Video-Editor]]
