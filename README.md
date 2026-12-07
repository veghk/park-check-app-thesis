# Park Check

[![Tests](https://github.com/veghk/park-check-app-thesis/actions/workflows/tests.yml/badge.svg)](https://github.com/veghk/park-check-app-thesis/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Mobile parking enforcement app. An enforcer points the phone camera at a car, the app finds and reads the licence plate on the device, checks it against the company's registered plates, and lets the enforcer issue a violation on the spot.

<!-- demo GIF here -->

## How it works

1. **Detect.** A YOLOv8n segmentation model finds the plate in the camera frame and outlines its exact shape, so tilted plates work too.
2. **Straighten.** The four corners of the plate are used to warp it into a flat, front facing image.
3. **Read.** A small OCR model reads the plate text.
4. **Check.** The backend looks the text up among the company's registered plates and their validity dates.
5. **Act.** If the plate is not registered, the enforcer can file a violation with one tap. Every check is logged with its GPS location.

Detection and OCR run entirely in the browser with ONNX Runtime Web, on WebGPU, WebGL or WASM, whichever the device supports. Camera images never leave the phone, only the plate text is sent.

A lightweight tracker follows each plate across frames and reads it only once it has been steady for a moment, so the same car is not checked twice.

## Features

**Enforcers**
- Live camera scanning, several plates in view at once
- One tap violations with notes
- Check history
- Offline mode: checks are queued and sent when the connection comes back
- Installable as an app (PWA)

**Company admins**
- Manage registered plates with owner and validity period
- Manage enforcer accounts

## Model training

The plate detector is a YOLOv8n-seg model fine-tuned on a public licence plate dataset from Roboflow (50 epochs, 416 px input) and exported to ONNX. The full training run, with loss curves and mAP evaluation on the validation and test sets, is in [ai/train_plate_segment_detector.ipynb](ai/train_plate_segment_detector.ipynb).

OCR uses the pre-trained `european-plates-mobile-vit-v2` model.

## Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + Vite, PWA (Service Worker + manifest) |
| Detection | YOLOv8n-seg ONNX, runs via ONNX Runtime Web (WebGPU / WebGL / WASM) |
| OCR | european-plates-mobile-vit-v2 ONNX model, WASM backend |
| Backend | Django 4.2 + Django REST Framework, JWT auth (simplejwt) |
| Database | PostgreSQL 16 |
| Serving | Nginx (frontend + reverse proxy to Django) |
| Deployment | Docker Compose |

## Setup

```bash
cp .env.example .env   # then set DJANGO_SECRET_KEY and POSTGRES_PASSWORD
docker-compose up --build -d
docker-compose exec backend python manage.py createsuperuser
```

App at `http://localhost`, admin panel at `http://localhost/admin/`.

Use the Django admin to create a `Company` and a `CompanyAdmin` profile, then log in to the app as that admin to manage plates and enforcers.
