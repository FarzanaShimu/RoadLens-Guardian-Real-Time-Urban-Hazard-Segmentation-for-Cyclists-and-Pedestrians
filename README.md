# RoadLens Guardian

> Real-time urban hazard segmentation for cyclists and pedestrians

## 1. Project Overview

**RoadLens Guardian** is a GitHub-ready project idea focused on **road-scene segmentation, safety AI, mobile perception, edge reasoning**.

Cyclists and pedestrians need instant awareness of hazards such as potholes, blocked lanes, or approaching vehicles. This project provides privacy-preserving road-scene understanding on-device with risk summarization.

**Target area:** Snapdragon / Android edge AI  
**Primary users:** cyclists, e-scooter riders, pedestrians, mobility researchers

This repository is designed as a portfolio-grade edge AI project. The final target is **fully offline inference on a Snapdragon-powered Android device (for example, Galaxy S24 Ultra)**. When a larger model is mentioned, it is meant for the **desktop training/distillation/benchmark side**, while the shipped mobile app remains privacy-preserving and offline-first.

---

## 2. Why This Project Matters

This project has the ability to think across:

- model design
- optimization and quantization or systems tuning
- runtime constraints
- reproducible benchmarking
- product-style engineering and evaluation

---

## 3. Core Features

- Real-time segmentation of road, curb, bike lane, sidewalk, vehicles, and obstacles
- Detection of potholes, cones, parked cars, and temporary barriers
- Local agent that generates short hazard summaries and route warnings
- Risk-scoring engine based on proximity, lane occupancy, and motion cues
- Offline demo mode for recorded urban footage

---

## 4. Proposed System Architecture

1. Video frames captured continuously on the phone
2. Scene parser segments road structure and motion-relevant objects
3. Hazard detector flags dangerous or unexpected obstacles
4. Reasoning layer translates visual state into warning summary
5. UI overlays highlight safe and unsafe regions

---

## 5. Recommended Tech Stack

- Android, CameraX, OpenGL/Canvas overlays
- Mobile segmentation and detection models
- Optional optical-flow or lightweight tracking module
- ONNX / LiteRT / Qualcomm AI deployment path
- Benchmark scripts for thermal and FPS stability


---

## 6. Data / Workload Ideas

BDD100K, Mapillary Vistas, Cityscapes, pothole datasets, and recorded bike-camera clips.


---

## 7. Milestone Plan

### Phase 1
Start with static semantic segmentation baseline

### Phase 2
Add hazard-specific detection classes

### Phase 3
Integrate risk scoring and text warning engine

### Phase 4
Optimize camera pipeline and overlay rendering

### Phase 5
Evaluate under day/night and high-motion settings

### Final Deliverable
A working demo, a benchmark report, and clear ablations showing what changed performance or accuracy.

---

## 8. Evaluation Metrics

- Class IoU for road and lane-related classes
- Hazard recall
- Warning latency
- FPS on S24 Ultra target resolution
- Thermal stability over 10–15 minute session

---

## 9. Suggested Repository Structure

```text
roadlens-guardian/
├── README.md
├── app/ or src/
├── models/
├── scripts/
├── configs/
├── notebooks/ or reports/
├── benchmarks/
├── assets/
└── docs/
```


---
