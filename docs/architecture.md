# Planned system architecture

```mermaid
flowchart TD
    A[Video or image input] --> B[Frame preprocessing]
    B --> C[Person detector]
    C --> D[Multi-object tracker - planned]
    D --> E[Event analysis - planned]
    E --> F[Visualization and reporting - planned]
    C -. profiling .-> G[Performance evaluation]
    D -. profiling .-> G
```

The detector produces person bounding boxes and confidence scores. The planned tracker consumes detections in temporal order and emits track IDs, trajectories and states. Event logic operates on tracks rather than raw detections. Keeping these interfaces separate allows each component to be evaluated and replaced independently.

The original proposal considered YOLO26n, YOLO11n and YOLOv8n as initial lightweight candidates. Historical training used YOLO26s; the baseline experiment record will document the actual configuration rather than imply that all alternatives were trained.

ByteTrack is the planned reference tracker, not an implemented or evaluated component in this commit. Occlusion robustness is a cross-cutting evaluation topic rather than a separate deployed module. No throughput guarantee is made before end-to-end profiling.
