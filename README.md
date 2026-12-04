# Gun Detection Pilot Evaluation

A simulated PM-style pilot evaluation of an AI gun detection model, modeled on how a security AI product would evaluate and tune a detection pilot before production deployment.

**What this demonstrates**: structured evaluation methodology, precision/recall tradeoff analysis, and a deployment recommendation grounded in real product tradeoffs, not just a model training exercise.

## Summary

Fine-tuned YOLOv8n on a public 9,314-image gun detection dataset, then evaluated the model across five confidence thresholds to determine the right operating point for a security deployment. Manually reviewed a sample of predictions to identify systematic failure patterns.

## Results

| Threshold | Precision | Recall | mAP50 |
|---|---|---|---|
| 0.25 | 0.664 | 0.286 | 0.246 |
| 0.40 | 0.773 | 0.211 | 0.196 |
| 0.50 | 0.829 | 0.175 | 0.164 |
| 0.60 | 0.902 | 0.134 | 0.130 |
| 0.75 | 0.975 | 0.072 | 0.074 |

> Note: mAP50 is computed across the full confidence range, so the per threshold values above are only a rough signal. Precision and recall are the numbers that matter for choosing an operating point.

![Precision vs Recall by Confidence Threshold](precision_recall_chart.png)

## Key Takeaways

- **Recall was the bottleneck, not precision.** Even at the most permissive threshold (0.25), the model only caught 28.6% of real guns in the validation set. This matters more than it sounds: a security detection system that misses 70%+ of real threats has limited practical value regardless of how few false alarms it generates.
- **Recommendation**: deploy at a low threshold (0.25–0.4) and route all detections through human review rather than automated action. This prioritizes catching real threats over minimizing alert volume, the right tradeoff when a missed detection is far costlier than a false alarm.
- **Manual review of failure cases** surfaced two concrete, actionable patterns: the model missed rotated/inverted images entirely, and struggled with cluttered multi-person scenes and non-standard holding angles, even in good lighting. See `false_negative_orientation.jpg` and `false_negative_scene_clutter.jpg` for annotated examples.

## Repo Contents

- [`report.md`](report.md) — full write-up: methodology, results, threshold tradeoff interpretation, pattern analysis, and limitations
- [`notebook.ipynb`](notebook.ipynb) — training and evaluation notebook (Colab)
- `threshold_sweep.csv` — raw metrics across all five thresholds
- `precision_recall_chart.png` — tradeoff visualization
- `false_negative_orientation.jpg` — example of a missed detection on a rotated/inverted image
- `false_negative_scene_clutter.jpg` — example of a missed detection in a cluttered multi-person scene
- `true_positive_clean_framing.jpg` — example of a correct, high-confidence detection on a clean, well-framed shot

## Method

- **Dataset**: [Guns dataset](https://universe.roboflow.com/) via Roboflow Universe, 9,314 labeled images, YOLO format
- **Model**: YOLOv8n, fine-tuned for 25 epochs (pretrained COCO weights have no "gun" class)
- **Evaluation**: precision, recall, and mAP50 computed on a 1,547-image held-out validation set, swept across five confidence thresholds

Full methodology, limitations, and next-step recommendations are in [`report.md`](report.md).
