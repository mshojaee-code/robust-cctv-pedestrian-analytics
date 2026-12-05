# Project scope

## Problem

Pedestrian detection and tracking in crowded scenes is challenging because people overlap, appear small at long distances, are partially visible and can be confused with the background. The project investigates these limitations under a restricted-compute development workflow.

## Initial requirements

| Item | Scope |
|---|---|
| Input | Fixed-camera video or surveillance-like images |
| Detection | One class: person; full-body bounding boxes |
| Tracking | Single-camera multi-object tracking |
| Training | Transfer learning from pretrained models; Colab GPU budget |
| Analytics | Planned line crossing, zone occupancy and dwell time |
| Deployment goal | Real-time or near-real-time, subject to measured hardware performance |

Low-light robustness is a possible investigation, not a demonstrated capability. Cross-camera tracking, face recognition, crime prediction and training a detector from scratch are excluded.

## Milestones

1. Detection baseline, diagnostics, controlled comparisons where possible and candidate selection.
2. Tracking baseline and error analysis using a frozen detector.
3. Event analysis and integration.
4. Runtime profiling, optimization and demonstration.

The repository is being assembled after the historical detection experiments. Scope is derived from the original project proposal, with the detection-first milestone ordering used during development. Future milestones are plans, not completed features.
