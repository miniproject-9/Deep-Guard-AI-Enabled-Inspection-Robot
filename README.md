# DEEP GUARD – AI-Enabled Inspection Unit for Tunnels

An AI-powered inspection system designed to assist in identifying cracks and potential leakage-related hazards in tunnels and underground infrastructure.

## Project Overview

Deep Guard is an AI-enabled mobile inspection unit developed to support safer and more efficient tunnel inspections. The prototype integrates camera-based monitoring, environmental sensing and computer vision to identify structural defects and monitor environmental conditions.

The system uses the YOLOv8 object detection model for crack detection and sensor-based monitoring for environmental parameters.

## Prototype

![Deep Guard Prototype](images/deep-guard-prototype.webp)

The prototype integrates a mobile inspection platform with onboard
electronics, camera-based monitoring and environmental sensors
for tunnel inspection applications.

## Problem Statement

Manual inspection of tunnels and underground infrastructure can be time-consuming and may expose inspection personnel to hazardous environments.

Deep Guard aims to support this process through:
- Camera-based visual inspection.
- AI-based crack detection.
- Environmental monitoring using gas sensors.
- Mobile inspection and positional tracking.

## Key Features

- **Crack Detection:** YOLOv8-based detection of visible cracks.
- **Environmental Monitoring:** MQ-135 sensor for monitoring air-quality-related changes.
- **Live Visual Monitoring:** Camera and lighting system for capturing tunnel conditions.
- **Mobile Inspection:** Prototype designed to navigate underground inspection environments.
- **Inspection Support:** Intended to help identify areas requiring further examination.

## System Architecture

The prototype combines hardware and software components:

| Component | Purpose |
|---|---|
| Raspberry Pi 5 (4GB) | Main processing unit |
| ESP32 | Microcontroller-based hardware integration |
| Fisheye Camera | Visual data collection |
| MQ-135 Sensor | Environmental monitoring |
| YOLOv8 | Crack detection |
| Odometry | Positional tracking support |

## Methodology

1. **Data Collection:** Tunnel-related crack images are collected using a camera and a crack image dataset.
2. **Data Preparation:** The dataset is prepared in YOLO format using Roboflow.
3. **Model Training:** A pretrained YOLOv8n model is fine-tuned for crack detection.
4. **Defect Detection:** The trained model identifies cracks in test images.
5. **Environmental Monitoring:** Sensor readings are used to monitor environmental conditions.
6. **Inspection Support:** Visual and sensor information can support the identification of areas requiring further inspection.

## Model Performance

The following are the previously recorded validation results from the project notebook:

| Metric | Recorded Result |
|---|---:|
| Precision | 81.9% |
| Recall | 72.0% |
| mAP@0.5 | 76.9% |
| mAP@0.5:0.95 | 56.9% |

*Note: These are historical results recorded during the original model validation, not results from a fresh training run.*

## Technologies Used

- Python
- YOLOv8
- Roboflow
- OpenCV
- Raspberry Pi
- ESP32
- MQ-135 Sensor
- Computer Vision
- Deep Learning

## Repository Structure

```text
Deep-Guard-AI/
│
├── README.md
├── Deep_Guard_Project_Presentation.pdf
│
├── notebooks/
│   └── dataset.ipynb
│
├── images/
│
└── results/
```

## Team Members

- Manna Flora
- Asher Thomas John
- Renil Mathew Chacko
- Sethrong Sangtam

## Project Presentation

The project was presented at an international conference hosted by LBS Institute.

## Future Improvements

- Improve crack detection accuracy with a larger and more diverse dataset.
- Integrate additional environmental sensors.
- Enhance real-time monitoring and positional tracking.
- Develop more comprehensive inspection reports and visualization.

---

**Project Type:** Final Year Engineering Project  
**Domain:** Artificial Intelligence, Machine Learning, Computer Vision and Embedded Systems
