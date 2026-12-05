# Evaluation methodology

## Core detection measures

Report AP50, AP50–95, precision, recall and false positive/negative counts. Include AP75, size-stratified AP/recall, visibility and density breakdowns, and inference latency where the evidence supports them. Report exact resolution, checkpoint, confidence, matching and ignore policies, candidate cap, hardware and software versions.

## Historical external audit convention

The following documents the later development-audit convention, not a claim that the initial native baseline used identical settings:

| Setting | Value |
|---|---|
| Development split | 1,500 images |
| Inference resolutions | 640 and 960 pixels |
| Cached confidence floor | 0.001 |
| External candidate cap | 300 per image |
| Main count threshold | 0.05 |
| Matching IoU | 0.5 |
| Ignore-region IoA | 0.5 |
| Post-processing in original cache | NMS disabled |
| External AP convention | COCO-style AP, maxDets=100 |

Native trainer validation and external audits are separate protocols. The external AP convention is not the official CrowdHuman evaluator. Fixed-threshold comparisons can conflate confidence calibration and detection quality; matched false positives per image (FPPI) and threshold sweeps complement these comparisons. Error categories based on overlap are diagnostic proxies rather than verified causal labels. Conventional object detection does not define a useful true-negative count.

## Experimental integrity

Keep checkpoints, training histories, exact split identifiers, seeds and configs associated with each result. Prefer matched training budget and initialization for causal ablations. Explicitly label comparisons lacking a matched continuation control. Do not tune on the final holdout. Runtime comparisons require the same hardware, resolution, batching and timing definition.

## Tracking (planned)

Use a fixed detector for the initial tracker comparison; record detection thresholds and output format. Evaluate association and identity preservation using HOTA, IDF1, MOTA, ID switches and runtime. Results and final sequence assignments will be documented after actual execution.
