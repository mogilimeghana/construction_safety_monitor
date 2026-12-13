# 🏗️ Construction Site Safety Monitoring System

An AI-powered construction site safety monitoring system that uses Computer Vision, Deep Learning and Machine Learning to detect Personal Protective Equipment (PPE), track workers, assess safety compliance and classify worker risk levels.

## 📌 Project Overview

Construction sites are hazardous environments where workers must wear appropriate safety equipment. Manual monitoring is time-consuming and may fail to identify safety violations consistently.

This project integrates object detection, worker tracking, PPE association and risk classification into an automated safety monitoring pipeline.

## 🚀 Key Features

- Automated PPE detection using fine-tuned YOLO26n.
- Individual worker detection using a pretrained YOLO model.
- Multi-object tracking using ByteTrack.
- Unique tracking IDs for individual workers.
- Bounding-box-based PPE-to-worker association.
- Evidence-based safety compliance assessment across video frames.
- Worker risk classification using XGBoost.
- Interactive Streamlit dashboard.
- Video analysis and downloadable safety reports.

## 🦺 PPE Detection Categories

- Safety Helmets
- Safety Vests
- Gloves
- Safety Goggles
- Safety Boots

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| YOLO26n | PPE object detection |
| YOLO | Worker detection |
| ByteTrack | Multi-object tracking |
| OpenCV | Video and image processing |
| PyTorch | Deep learning framework |
| XGBoost | Worker risk classification |
| Streamlit | Interactive dashboard |
| NumPy | Numerical computations |
| Pandas | Data processing and analysis |
| Scikit-learn | Machine learning utilities |
| Matplotlib | Performance visualization |

## 🏛️ System Architecture

```mermaid
flowchart TD
    A[Construction Site Video] --> B[OpenCV Video Processing]
    B --> C[YOLO Worker Detection]
    B --> D[YOLO26n PPE Detection]
    C --> E[ByteTrack Worker Tracking]
    D --> F[PPE-to-Worker Association]
    E --> F
    F --> G[Multi-frame Evidence Collection]
    G --> H[PPE Compliance Assessment]
    H --> I[XGBoost Risk Classification]
    H --> J[Streamlit Dashboard]
    I --> J
    J --> K[Downloadable Safety Reports]
```

## ⚙️ How It Works

1. The user uploads a construction site video.
2. OpenCV processes the video frame by frame.
3. YOLO detects individual construction workers.
4. YOLO26n detects PPE items and missing equipment.
5. ByteTrack assigns unique tracking IDs to workers.
6. Detected PPE items are associated with corresponding workers.
7. Evidence is collected across multiple video frames.
8. Worker-level PPE compliance is evaluated.
9. XGBoost classifies eligible workers based on their risk levels.
10. The results are displayed through the Streamlit dashboard.

## 📊 Datasets Used

| Dataset | Number of Images |
|---------|-----------------:|
| Mendeley PPE Dataset | 2,286 |
| Ultralytics Construction-PPE Dataset | 1,416 |
| Total | 3,702 |

Dataset annotations are standardized into a common class structure for model training.

## 🔍 PPE Compliance Assessment

The system evaluates PPE detection evidence using the following categories:

- Detected
- Negative
- Conflicting
- Insufficient Evidence

This approach helps avoid making compliance decisions based on a single video frame.

## ⚠️ Risk Classification

The XGBoost classifier analyses PPE-related features and categorizes eligible workers into:

- Low Risk
- High Risk

## 📂 Repository Structure

```text
construction_safety_monitor/
├── scripts/
├── .gitignore
├── requirements.txt
└── README.md
```

## 💻 Installation

Clone the repository:

```bash
git clone https://github.com/mogilimeghana/construction_safety_monitor.git
cd construction_safety_monitor
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

The appropriate PyTorch installation may depend on your CPU or CUDA environment. Trained model weights, datasets and additional dashboard dependencies may need to be configured separately.

## 🎯 Applications

- Construction site safety monitoring
- Workplace PPE compliance inspection
- Industrial safety management
- Worker-level safety assessment
- AI-assisted safety supervision

## 🔮 Future Enhancements

- Live CCTV camera integration.
- Automated safety violation notifications.
- Cloud-based monitoring.
- Improved detection under low-light and occlusion conditions.
- Multi-camera worker tracking.
- Mobile application integration.

## ⚠️ Limitations

Detection performance may be affected by lighting, camera distance, overlapping workers and occlusion. The system is intended to assist safety supervisors rather than replace professional safety inspections.

## 🎓 Academic Project

Developed as a collaborative academic project at the Indian Institute of Information Technology, Nagpur (IIIT Nagpur).

## 🤝 Acknowledgements

- Ultralytics YOLO
- ByteTrack
- OpenCV
- XGBoost
- Streamlit
- Mendeley Data

Original project repository:
https://github.com/Palson-75/construction_safety_monitor
