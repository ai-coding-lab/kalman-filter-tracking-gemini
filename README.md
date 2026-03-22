# Cyber Kalman Tracker (サイバー・カルマン・トラッカー)

## Overview
A high-tech web application that predicts and tracks mouse cursor movement using a Kalman filter. 
Visualized with a cyberpunk aesthetic for YouTube Shorts (9:16).

## Features
- Real-time mouse tracking with Gaussian noise.
- Kalman Filter (Predict & Update) for noise reduction and future prediction.
- Uncertainty visualization (Covariance Ellipse).
- HUD with real-time counters and status displays.
- Visual effects: Trails, Noise bursts, and Glow.

## Tech Stack
- Vanilla JavaScript
- Canvas API
- Nginx (Docker)

## Getting Started
```bash
docker compose up -d
```
Access at `http://localhost:8888`.
