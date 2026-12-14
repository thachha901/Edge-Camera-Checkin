# Edge Camera Check-in & Face Analytics System

A GPU-accelerated edge video analytics and automated check-in system designed for real-time camera streaming, clean live monitoring, face quality filtering, and identity matching.

---

## 1. Demo Video

> **[Demo Video Placeholder]** — Drag and drop your `.mp4` demo recording here in GitHub's web editor.

---

## 2. High-Level Pipeline

```mermaid
flowchart LR
    A["Camera Stream"] --> B["Video Ingestion & Decoding"]
    B --> C["Clean Live Stream UI"]
    B --> D["AI Detection & Tracking"]
    D --> E["Quality & Attribute Filtering"]
    E --> F["Face Matching & Check-in Events"]
```

---

## 3. Key Capabilities

* **Clean Real-Time Monitoring:** Decouples live video display from AI processing for smooth playback, rendering bounding boxes only on captured event snapshots.
* **GPU-Accelerated Analytics:** Offloads video decoding, detection, and multi-object tracking to the GPU for low-latency edge performance.
* **Quality & Attribute Filtering:** Evaluates face sharpness, pose, and attributes (mask / eyewear) before running recognition.
* **Event & Unknown Review Workflow:** Automatically logs check-in events and groups unrecognized faces for review and database enrollment.

---

## 4. Project Structure

```text
Edge-Camera-Checkin/
├── face-stream/        # Video ingestion, tracking, quality filtering & live web UI
├── face-engine/        # Feature extraction & vector matching service
└── face-attributes/    # Auxiliary face attribute models
```
