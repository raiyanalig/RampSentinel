
# ✈️ RampSentinel AI
### Distributed Computer Vision Platform for Airport Ground Movement Monitoring

<p align="center">
  <strong>Aircraft Detection • Multi-Object Tracking • Apron Intelligence • Distributed Inference</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/Computer%20Vision-YOLO-green" />
  <img src="https://img.shields.io/badge/Tracking-ByteTrack-orange" />
  <img src="https://img.shields.io/badge/Backend-NestJS-red?logo=nestjs" />
  <img src="https://img.shields.io/badge/Streaming-Apache%20Kafka-black?logo=apachekafka" />
  <img src="https://img.shields.io/badge/Deployment-Docker-blue?logo=docker" />
</p>

**RampSentinel AI** is a vision-first, distributed airport ground-movement monitoring platform designed to detect and track aircraft, monitor configurable apron taxi lanes, identify potential movement-rule deviations and maintain historical aircraft movement records.

The platform combines deep-learning-based Computer Vision, multi-object tracking, aircraft surveillance data and an event-driven microservices architecture to provide a centralized view of airport apron operations.

> **Project Status:** Under Development 🚧

---

## 1. Problem Statement

Airport aprons and taxiways involve the coordinated movement of multiple aircraft within designated areas.

Monitoring these movements can be challenging because of:

- Multiple aircraft operating simultaneously.
- Temporary camera occlusions.
- Changing weather and lighting conditions.
- Limited visibility across different apron areas.
- Difficulty maintaining continuous aircraft tracking.
- Fragmented surveillance and movement records.
- Time-consuming incident investigation.

Traditional monitoring workflows rely on surveillance infrastructure, operational procedures and human observation.

RampSentinel AI aims to develop a Computer Vision-powered monitoring platform that can automatically analyze airport surveillance videos, track aircraft movements and identify potential deviations from configurable apron movement rules.

The goal is to improve situational awareness and support airport operations and incident investigation through visual intelligence and distributed processing.

## 2. Project Objectives

The primary objectives are:

1. Develop an aircraft detection system using deep learning.
2. Implement multi-object tracking across video frames.
3. Monitor aircraft movement using configurable virtual apron zones.
4. Identify potential taxi-lane and restricted-zone deviations.
5. Integrate available ADS-B telemetry for aircraft identity association.
6. Build a distributed inference pipeline using Apache Kafka.
7. Develop backend services using Node.js and NestJS.
8. Create an interactive aircraft monitoring dashboard using React.
9. Maintain historical movement records and event evidence.
10. Evaluate detection accuracy, tracking performance and distributed processing efficiency.

## 3. Key Features

### A. Aircraft Detection

Use YOLO-based object detection to identify aircraft in airport surveillance videos.

Planned capabilities:

- Aircraft localization.
- Bounding-box generation.
- Confidence-score calculation.
- Video-frame processing.
- Model evaluation and optimization.

**Technologies:** Python, PyTorch, YOLO, OpenCV.

### B. Multi-Object Tracking

Integrate object tracking algorithms to maintain aircraft identities across consecutive video frames.

Planned capabilities:

- Persistent tracking IDs within video sequences.
- Aircraft trajectory estimation.
- Object association.
- Occlusion handling.
- Tracking-performance evaluation.

**Technologies:** ByteTrack, BoT-SORT, Kalman Filters, OpenCV.

### C. Virtual Apron & Taxi-Lane Monitoring

Develop a configurable virtual representation of an airport apron.

Planned capabilities:

- Define virtual taxi lanes.
- Configure restricted zones.
- Mark parking stands.
- Monitor aircraft occupancy.
- Detect movement-rule deviations.
- Identify unexpected stops.
- Analyze aircraft movement direction.

Camera calibration and geometric transformations will be used to associate image coordinates with virtual apron zones.

### D. ADS-B Integration

Integrate available aircraft surveillance telemetry to associate visual observations with aircraft identities.

Potential data fields:

- Aircraft identification.
- Position.
- Ground speed.
- Track or heading.
- Timestamp.
- Altitude, where relevant.

The system will use time and position correlation to estimate whether an ADS-B observation matches a visually tracked aircraft.

Missing or conflicting telemetry will be handled separately rather than being treated as a confirmed match.

### E. Real-Time Event Detection

Generate events when configured movement conditions are satisfied.

Planned event categories:

| Event | Description |
|---|---|
| Lane Deviation | Aircraft enters an incorrectly configured virtual lane |
| Restricted Zone Entry | Aircraft enters a restricted virtual area |
| Unexpected Stop | Aircraft remains stationary beyond a configured threshold |
| Direction Deviation | Observed movement conflicts with configured direction |
| Tracking Loss | Previously tracked aircraft becomes unavailable |
| Identity Mismatch | Visual and telemetry associations disagree |

Events will include timestamps, camera information, aircraft tracking references and supporting visual evidence.

All events are intended for operator review.

### F. Historical Movement & Incident Replay

Maintain historical aircraft movement information.

Planned capabilities:

- Aircraft tracking history.
- Camera-wise detection records.
- Movement trajectory visualization.
- Event history.
- Video evidence references.
- Incident review status.
- Historical monitoring analytics.

## 4. System Architecture

RampSentinel AI follows a distributed microservices architecture.

```mermaid
flowchart TD
    A[Airport Surveillance Videos] --> B[Video Ingestion Service]
    B --> C[Apache Kafka]
    
    C --> D[Python CV Worker 1]
    C --> E[Python CV Worker 2]
    C --> F[Python CV Worker 3]
    
    D --> G[Detection and Tracking Events]
    E --> G
    F --> G
    
    H[ADS-B Telemetry] --> I[Telemetry Service]
    I --> J[Kafka Telemetry Events]
    
    G --> K[Aircraft Tracking and Association]
    J --> K
    
    K --> L[Apron Rule Engine]
    L --> M[Event Management Service]
    
    M --> N[(PostgreSQL / PostGIS)]
    M --> O[(Redis)]
    B --> P[(MinIO Object Storage)]
    
    Q[NestJS API Gateway] --> M
    N --> Q
    O --> Q
    P --> Q
    
    Q --> R[React Dashboard]
```

### Main Architectural Components

| Component | Responsibility |
|---|---|
| Video Ingestion | Accept and manage video-processing jobs |
| Python CV Workers | Run aircraft detection and tracking |
| Kafka | Distribute jobs and processing events |
| Tracking Engine | Maintain aircraft tracks |
| ADS-B Service | Process aircraft telemetry |
| Apron Rule Engine | Evaluate configurable movement rules |
| NestJS API Gateway | Manage application APIs |
| PostgreSQL | Store aircraft and event records |
| PostGIS | Store spatial information |
| Redis | Maintain live tracking state and caching |
| MinIO | Store video and inspection evidence |
| React Dashboard | Visualize monitoring information |

## 5. Technology Stack

### Programming & Computer Vision

- Python
- PyTorch
- YOLO
- OpenCV
- NumPy
- SciPy

### Object Tracking

- ByteTrack
- BoT-SORT
- Kalman Filters

### Aircraft Telemetry

- ADS-B
- Aircraft position and identity association

### Backend Development

- Node.js
- NestJS
- FastAPI
- REST APIs

### Distributed Systems

- Apache Kafka
- Event-driven architecture
- Producer-consumer patterns
- Distributed inference workers

### Database & Storage

- PostgreSQL
- PostGIS
- Redis
- MinIO

### Frontend

- React
- TypeScript
- Tailwind CSS
- Three.js (planned for advanced visualization)

### Deployment & Development

- Docker
- Docker Compose
- Linux
- Git
- GitHub

## 6. Repository Structure

The planned repository structure is:

```text
RampSentinel-AI/
│
├── frontend/
│   └── dashboard/
│       ├── src/
│       └── public/
│
├── backend/
│   └── api-gateway/
│       ├── src/
│       └── test/
│
├── services/
│   ├── video-ingestion/
│   ├── aircraft-detection/
│   ├── object-tracking/
│   ├── adsb-integration/
│   └── apron-rule-engine/
│
├── models/
│   ├── training/
│   ├── evaluation/
│   └── weights/
│
├── kafka/
│   ├── producers/
│   ├── consumers/
│   └── configuration/
│
├── database/
│   ├── schemas/
│   └── migrations/
│
├── infrastructure/
│   ├── docker/
│   └── monitoring/
│
├── tests/
│
├── docs/
│   ├── architecture.md
│   ├── dataset.md
│   └── evaluation.md
│
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

## 7. Dataset & Research Resources

The initial development will use publicly available aviation datasets.

### TartanAviation

A large-scale aviation dataset containing aircraft images, videos, bounding-box annotations and associated ADS-B trajectories.

Potential applications:

- Aircraft detection.
- Aircraft tracking.
- Visual and telemetry association.
- Aircraft movement analysis.

Repository: [TartanAviation – GitHub](https://github.com/castacks/tartan_air)

Research: [TartanAviation – Scientific Data](https://doi.org/10.1038/s41597-023-02139-0)

### AGVS-T24

An airport ground video surveillance dataset introduced for aircraft tracking research.

Potential applications:

- Multi-object tracking.
- Aircraft movement analysis.
- Tracking under different lighting and surveillance conditions.

The dataset will be investigated for availability and permitted research use before integration.

**Dataset policy:** Original dataset annotations and licensing conditions will be preserved. Training and evaluation splits will be organized by video sequence to avoid leakage from consecutive frames.

## 8. Development Roadmap

The project will be developed incrementally.

- [ ] **Phase 1:** Dataset exploration and preparation.
- [ ] **Phase 2:** Aircraft detection using YOLO.
- [ ] **Phase 3:** Multi-object tracking using ByteTrack.
- [ ] **Phase 4:** Virtual apron and taxi-lane configuration.
- [ ] **Phase 5:** Movement-rule evaluation engine.
- [ ] **Phase 6:** Kafka-based distributed inference.
- [ ] **Phase 7:** NestJS backend and database integration.
- [ ] **Phase 8:** ADS-B data integration.
- [ ] **Phase 9:** React monitoring dashboard.
- [ ] **Phase 10:** Docker deployment and performance evaluation.

Progress will be updated as each component is implemented and tested.

## 9. Evaluation Metrics

The platform will be evaluated using measurable Computer Vision and distributed-systems metrics.

| Component | Metrics |
|---|---|
| Aircraft Detection | Precision, Recall, mAP50, mAP50-95 |
| Object Tracking | IDF1, HOTA, MOTA |
| Identity Association | Matching Precision and Recall |
| Event Detection | Event Precision, Recall and F1 |
| Inference Engine | Latency and FPS |
| Distributed Processing | Throughput and Kafka Consumer Lag |
| System Reliability | Failed Jobs, Retry Rate and Worker Availability |

Performance measurements will be documented using actual experiments and reproducible test configurations.

## 10. Getting Started

### Prerequisites

- Python 3.x
- Node.js
- Git
- Docker and Docker Compose
- Linux, WSL2 or a compatible development environment

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/RampSentinel-AI.git

cd RampSentinel-AI
```

### Create Python Environment

```bash
python -m venv .venv
```

Activate it:

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### Install Dependencies

Python and Node.js dependency files will be added as their respective services are implemented.

```bash
pip install -r requirements.txt
```

```bash
cd backend/api-gateway
npm install
```

### Deployment

Docker Compose configurations will be provided after the Kafka, database and application services are implemented.

See the project documentation for the latest verified setup instructions.

## 11. Future Enhancements

Potential future extensions include:

- Multi-camera aircraft identity association.
- ONNX-based inference optimization.
- GPU-accelerated inference.
- Automated camera-health monitoring.
- Advanced aircraft re-identification.
- Real-time ADS-B correlation.
- Distributed worker autoscaling.
- Advanced 3D apron visualization.
- Historical movement analytics.
- Performance monitoring and observability.

## 12. Important Scope & Safety Disclaimer

RampSentinel AI is an academic and engineering prototype intended for research and demonstration.

It is not a certified airport surveillance, air traffic control or aircraft collision-prevention system.

Movement-rule evaluations use configurable simulation rules and must not be interpreted as official airport operating procedures.

All potential events require human review. Real-world deployment would require airport authorization, validated surveillance infrastructure, aviation-domain expertise, extensive safety testing and regulatory approval.

## 13. Author

**Developer:** [Your Full Name]

**GitHub:** [Your GitHub Profile]

**Project:** RampSentinel AI

**Domain:** Computer Vision | Distributed Systems | Aviation Technology

---

<p align="center">
  <strong>Building intelligent systems for safer and smarter airport ground operations.</strong>
</p>
