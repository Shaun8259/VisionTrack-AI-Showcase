# VisionTrack AI

**See what moves. Know what matters.**

VisionTrack AI turns recorded video and live camera feeds into searchable object tracks. Follow a vehicle through a scene, inspect a detection at the frame where it happened, and review a plate reading before using it in a report.

![Animated traffic example with three color-coded vehicles crossing a counting line one at a time. The crossing count advances from zero to three.](assets/traffic.svg)

*Illustration using synthetic traffic. Each vehicle keeps its own color. The counter advances when its center crosses the dashed line. The animation loops, and the example uses no real footage.*

## How a video becomes a report

| Step | What happens in VisionTrack |
| --- | --- |
| **01 · Preview** | Upload a recording or connect a camera. For a recording, select a ten-second segment to check settings before processing the full file. |
| **02 · Detect** | Select a YOLO model. The YOLO26x Ultra Accuracy preset examines each frame at two resolutions to capture small objects and larger vehicles. This takes more processing time. |
| **03 · Track** | The tracker connects observations across frames. Colored outlines and trails help you follow individual objects. Vehicle matching checks whether a lost track and a later observation belong together. |
| **04 · Inspect** | Compare the original and annotated videos. Jump through the timeline, isolate a vehicle, or review uncertain plate readings alongside their image crops. |
| **05 · Report** | Explore object categories, movement heatmaps and activity over time. Export an annotated MP4, a PDF report, or structured CSV and JSON data. |

## Why the numbers differ

Imagine one car appears in 60 consecutive frames and crosses a counting line once.

| Detection events | Estimated unique vehicles | Line crossings |
| :---: | :---: | :---: |
| **60** | **1** | **1** |

The detector observes the car repeatedly. The tracker links those observations, and the crossing counter records a separate event. Occlusion, glare, motion blur and closely spaced vehicles can still lead to missed detections or duplicate tracks. Review the underlying video before relying on a count.

## Inside the workspace

- **Upload Studio** shows processing progress and supports checkpoint-based resume for interrupted work.
- **Live Camera** shows tracked objects and supports directional traffic counts.
- **Detection History** lets you search recordings, narrow the date range and reopen saved analyses.
- **Plate review** keeps uncertain OCR readings available for a person to check and correct.

## Technology and privacy

React and TypeScript power the workspace. A Python FastAPI service coordinates video processing with FFmpeg, OpenCV, YOLO and multi-object tracking. In a local installation, video and analysis history stay on the configured VisionTrack server. Firebase authentication is optional.

Use footage you have permission to process and review sensitive details before sharing exports. This public showcase contains an illustrated walkthrough only. The application source, trained models, credentials and recordings are kept outside this repository.

[GitHub profile · Shaun8259](https://github.com/Shaun8259)
