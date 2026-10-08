# Basic workflow

## The three-stage pipeline

1. **Detect Motion** — Identify motion in the source videos.

   <img src="images/motion-detection-stage-toggle.png" alt="Motion detection pipeline stage toggle" width="158">

2. **Analyse Motion (AI classifier)** — Classify tracked events.

   <img src="images/ai-prediction-stage-toggle.png" alt="AI prediction pipeline stage toggle" width="130">

3. **Review and validate detections** — Use the [[Review UI|Reviewing-Detections]] to inspect and label events.

   <img src="images/open-review-ui-button.png" alt="Open the Review UI button" width="104">

## How it works

The pipeline first detects motion within videos and tracks moving objects to produce a series of **events**.

Events are then classified based on their similarity to the bat class in the training data. Each tracked event receives a score from **0 to 1**, where 0 represents low similarity and 1 represents high similarity.

Depending on hardware used processing may be time and compute intensive. It is generally advisable to analyse multiple videos in a batch and review the outputs afterwards.

---

**Previous:** [[← Initial setup|Getting-Started]]

**Next:** [[Analysis settings →|Analysis-Settings]]