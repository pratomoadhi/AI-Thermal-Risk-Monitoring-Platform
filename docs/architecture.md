# Architecture

## Overview

The AI Thermal Risk Monitoring Platform is designed as a modular system with clear separation between:

- AI model training
- AI inference
- Backend API
- Frontend dashboard
- Database

## High-Level Architecture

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