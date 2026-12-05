# Robust CCTV Pedestrian Analytics

A computer vision portfolio project investigating robust person detection in crowded and occluded surveillance-like scenes, with single-camera multi-object tracking and video analytics as subsequent milestones.

## Project objectives

- Establish a reproducible pretrained and fine-tuned pedestrian detection baseline.
- Investigate detection errors by object size, visibility, crowd density and confidence.
- Evaluate targeted changes to training, architecture and post-processing against documented reference models.
- Build a tracking baseline using a fixed detector, then evaluate association and track-management improvements.
- Integrate video analytics and measure runtime performance.

## Scope and status

The initial system targets one class (person), fixed cameras and single-camera tracking. Training from scratch, cross-camera identification and crime prediction are outside the initial scope.

This is the foundation of a **retrospective publication** of the detection research. Detection experiments have already been conducted; their code, evidence and limitations will be imported in subsequent repository commits. This commit does not claim a runnable detector, independent test results, a completed tracker or production readiness.

## Documentation

- [Project scope](docs/project_scope.md)
- [System architecture](docs/architecture.md)
- [Dataset and split policy](docs/dataset.md)
- [Evaluation methodology](docs/evaluation_protocol.md)
- [Experiment documentation standard](docs/experiment_methodology.md)
- [Split provenance](data/split_provenance.json)

## Technical approach

Python, PyTorch, OpenCV, a pretrained YOLO detector and a planned ByteTrack reference tracker. The original proposal considered lightweight YOLO models; the historical detection experiments used YOLO26s. Existing methods are credited; development and implementation are AI-assisted, and observed outcomes are distinguished from hypotheses.

## References and publication

- [CrowdHuman](https://www.crowdhuman.org/)
- [CrowdHuman paper](https://arxiv.org/abs/1805.00123)
- [Ultralytics](https://github.com/ultralytics/ultralytics)
- [ByteTrack paper](https://arxiv.org/abs/2110.06864)
- [MOT20](https://motchallenge.net/data/MOT20/)

No third-party images, annotations or weights are distributed in this foundation package. Review applicable licenses before publishing code, models or demo media.
