# AI Thermal Risk Monitoring Platform

> An end-to-end AI-powered system for analyzing thermal images, predicting equipment risk levels, and providing an intuitive monitoring dashboard.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![PyTorch](https://img.shields.io/badge/PyTorch-AI-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## Overview

The **AI Thermal Risk Monitoring Platform** is a portfolio project that demonstrates how modern AI and backend technologies can be combined to build a production-inspired monitoring system.

Given a thermal image of industrial equipment, the platform predicts a risk level:

* 🟢 Low
* 🟡 Medium
* 🔴 High

The project covers the complete workflow:

* AI model training
* Image inference API
* Prediction history
* Monitoring dashboard
* Containerized deployment

The goal is to showcase software engineering best practices rather than only machine learning.

---

## Features

### Phase 1 (Current)

* AI model training pipeline
* Thermal image preprocessing
* Risk classification
* Model evaluation
* Saved trained model

### Phase 2

* FastAPI prediction service
* REST API
* Swagger documentation
* Input validation

### Phase 3

* Web dashboard
* Image upload
* Prediction visualization
* Prediction history

### Phase 4

* PostgreSQL integration
* User authentication
* Docker Compose deployment
* GitHub Actions CI

---

## Project Architecture

```text
                   Thermal Image
                         │
                         ▼
                  FastAPI Backend
                         │
         ┌───────────────┴───────────────┐
         ▼                               ▼
   AI Inference Service            PostgreSQL
         │                               │
         ▼                               ▼
  Risk Prediction                 Prediction History
         │
         ▼
     React Dashboard
```

---

## Technology Stack

| Layer                | Technology     |
| -------------------- | -------------- |
| Programming Language | Python         |
| AI Framework         | PyTorch        |
| Backend              | FastAPI        |
| Database             | PostgreSQL     |
| ORM                  | SQLAlchemy     |
| Validation           | Pydantic       |
| Frontend             | React + Vite   |
| Containerization     | Docker         |
| Testing              | pytest         |
| CI/CD                | GitHub Actions |

---

## Repository Structure

```text
thermal-risk-monitor/

├── backend/
│   ├── app/
│   ├── tests/
│   └── Dockerfile
│
├── frontend/
│
├── training/
│   ├── datasets/
│   ├── notebooks/
│   ├── models/
│   ├── train.py
│   └── evaluate.py
│
├── docs/
│
├── docker-compose.yml
│
└── README.md
```

---

## Getting Started

> Project setup instructions will be added as development progresses.

Eventually, running the entire platform will be as simple as:

```bash
docker compose up
```

---

## Development Roadmap

* [ ] Prepare dataset
* [ ] Implement preprocessing pipeline
* [ ] Train baseline CNN model
* [ ] Evaluate model performance
* [ ] Build inference API
* [ ] Save prediction history
* [ ] Build React dashboard
* [ ] Dockerize services
* [ ] Configure CI/CD
* [ ] Deploy demo environment

---

## Design Principles

This project follows several engineering principles:

* Modular architecture
* Clear separation of concerns
* Reproducible model training
* Testable code
* Container-first development
* Production-inspired project structure
* Well-documented APIs

---

## Future Improvements

Potential future enhancements include:

* Explainable AI (Grad-CAM)
* Model versioning
* Batch inference
* Background processing
* Role-based access control
* ONNX model optimization
* Prometheus metrics
* Grafana dashboards
* Kubernetes deployment

---

## Disclaimer

This project is intended for educational and portfolio purposes. It demonstrates software engineering and AI development practices using publicly available or synthetic datasets and is not designed for use in safety-critical industrial environments without additional validation.

---

## License

This project is licensed under the MIT License.
