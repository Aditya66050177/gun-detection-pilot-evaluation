# AI Video Analytics Pilot Evaluation: Gun Detection

**A simulated pilot evaluation exercise, modeled on real-world gun detection deployments**

## Problem Framing

Security teams deploying AI-based gun detection systems face a core tradeoff: how aggressively should the model flag potential threats? Set the detection threshold too low, and security staff are flooded with false alarms. Set it too high, and real threats slip through undetected.

This project simulates the kind of pilot evaluation a PM would run when a customer or reseller first deploys a gun detection product: train a baseline model, measure its accuracy, and determine what confidence threshold to recommend for production use. The goal is not to build a state-of-the-art detector, but to demonstrate the evaluation methodology, metric interpretation, and product tradeoffs involved in taking a pilot from raw model output to a deployment recommendation.

## Methodology

**Dataset**: A public gun detection dataset (9,314 labeled images, YOLO format, pre-split into train/valid/test) sourced from Roboflow Universe. Images span pistols and rifles in varied contexts, including held weapons, staged photos, and lower-quality web-scraped images.

**Model**: YOLOv8n (nano), the smallest variant in the YOLOv8 family, chosen for fast iteration. The pretrained COCO checkpoint has no "gun" class, so the model was fine-tuned on the gun dataset for 25 epochs on a single GPU (Tesla T4).

**Evaluation approach**: Standard object detection metrics, precision, recall, and mAP50, computed on a held-out validation set of 1,547 images (2,747 labeled gun instances). Metrics were recomputed across five confidence thresholds (0.25, 0.4, 0.5, 0.6, 0.75) to characterize the precision/recall tradeoff at each operating point.

## Results

**Final training metrics (default 0.5 confidence threshold):**

| Metric | Value |
|---|---|
| Precision | 0.505 |
| Recall | 0.396 |
| mAP50 | 0.401 |

**Confidence threshold sweep:**

| Threshold | Precision | Recall | mAP50 |
|---|---|---|---|
| 0.25 | 0.664 | 0.286 | 0.246 |
| 0.40 | 0.773 | 0.211 | 0.196 |
| 0.50 | 0.829 | 0.175 | 0.164 |
| 0.60 | 0.902 | 0.134 | 0.130 |
| 0.75 | 0.975 | 0.072 | 0.074 |

The pattern is a textbook precision/recall tradeoff: as the confidence threshold rises, the model becomes far more conservative about what it flags. At 0.75, it's correct 97.5% of the time it raises an alert, but it only catches 7.2% of actual guns in the footage. At 0.25, it catches nearly 4x more real guns (28.6% recall) at the cost of a third of its alerts being false positives.

It's also worth noting that training metrics were volatile epoch-to-epoch (e.g., recall dropped from 30.5% at epoch 9 to 19.2% at epoch 12 before recovering), a signal that would warrant flagging in a real pilot review rather than reading too much into any single checkpoint.

## Interpretation: What Threshold Should You Deploy At?

There's no universally correct threshold, the right answer depends on how the alerts are consumed downstream.

For a security context like gun detection, the cost of a missed detection (a real threat going unflagged) is generally much higher than the cost of a false alarm (a security guard checks a camera feed and finds nothing). This asymmetry argues for prioritizing recall over precision, even though it means tolerating more false positives.

**Recommendation**: Deploy at a lower threshold (0.25–0.4 range) and route all flagged detections through human review rather than triggering automated actions (e.g., lockdowns, alerts to law enforcement). This captures more real threats while using a human reviewer to filter out the higher false positive volume, a design pattern common in production security AI systems.

## Pattern Analysis: Manual Review of Failure Cases

A sample of 30 validation images was run through the model and manually reviewed against ground truth. 18 of the 30 (60%) produced no detections despite containing a labeled gun, a visible confirmation of the low recall measured in the threshold sweep above. Closer inspection of individual false negatives surfaced three recurring patterns:

**1. Orientation sensitivity.** One image showing two people holding rifles was rotated 180 degrees (upside-down). Despite the weapons being large, well-lit, and fully visible, the model missed both. This suggests the training data did not include rotated or inverted examples, a plausible gap given that security camera footage is rarely inverted, but worth flagging if the deployment context includes any non-standard camera mounting.

**2. Scene complexity and holding angle.** A daylight photo with multiple people and several rifles lined up against a wall, plus a pistol held at a sideways angle in the foreground, produced zero detections despite good lighting and clear visibility. This points to a likely gap in training data diversity: the model may perform well on canonical "gun pointed forward" poses but struggles with cluttered scenes, unusual grip angles, or multiple overlapping weapons.

**3. Confidence scales with framing quality.** By contrast, a set of cropped, centered, single-object gun images (isolated hand-and-gun close-ups) produced high-confidence correct detections (0.60 to 0.97 confidence across four examples). This confirms the model performs best on "clean," well-framed shots and confirms that its weaknesses concentrate in real-world clutter rather than in recognizing gun shape itself.

**Implication for a real pilot**: these patterns suggest that before deployment, the model would benefit from additional training data covering off-angle holds, multi-person scenes, and non-standard camera orientations, precisely the kind of "false positive/negative pattern logging" this role's job description calls out as a core responsibility.

## What This Doesn't Capture (Limitations)

This is a simulated evaluation, not a real pilot, and several things would differ in an actual Brivo deployment:

- **Training scale**: 25 epochs on a nano model is a fast baseline, not a production-grade model. Real deployments would use longer training, larger model variants, hyperparameter tuning, and likely a larger or more diverse dataset closer to actual camera footage conditions (lighting, camera angle, resolution, distance).
- **Real-world footage vs. staged/web images**: This dataset mixes staged photos and web-scraped images rather than actual security camera footage, which typically has lower resolution, worse lighting, and more challenging angles.
- **No qualitative failure analysis**: A full pilot review would include manual inspection of false positives and false negatives to identify systematic failure patterns (e.g., small/distant objects, occlusion, lighting conditions), which would refine both the model and the deployment threshold recommendation. This step is a natural next iteration on this evaluation.
- **Single metric dimension**: Real pilot reviews would also weigh latency, hardware constraints, and integration with existing camera infrastructure, factors outside the scope of this offline evaluation.

## What I'd Test Next in a Real Pilot

1. Manual review of a sample of false positives/negatives to identify failure patterns (angle, occlusion, lighting, distance)
2. A/B comparison of threshold settings against actual security team feedback (how many false alarms is a team willing to tolerate per day?)
3. Performance breakdown by weapon type (pistol vs. rifle) and by image quality tier, since aggregate metrics can mask disparities across subgroups
4. Testing on footage more representative of actual camera conditions rather than staged photos
