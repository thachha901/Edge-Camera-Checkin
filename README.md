# Edge Camera Check-in & Face Analytics System

A GPU-accelerated edge video analytics and automated check-in system designed for real-time camera streaming, clean live monitoring, face quality filtering, and identity matching.

---

## 1. Demo

<img width="1440" height="786" alt="Screenshot 2026-12-14 at 13 48 37" src="https://github.com/user-attachments/assets/afd2f45f-71ba-4a7f-947a-849f073d8dbc" />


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

---

## 5. Code Availability & Contact

The full source code is not published in this repository. For a walkthrough, a live demo, or work inquiries, contact **thachha901@gmail.com**.
