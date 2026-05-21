# 🚗 DriveSafe AI

> **Real-time driver fatigue detection powered by computer vision — keeping South African roads safer.**

---

## 📌 Overview

**DriveSafe AI** is a browser-based artificial intelligence system developed by **Group Fan Tech Sticks** as part of the **Capaciti Tech Career Accelerator AI Bootcamp (Week 3)**.

The system addresses **driver fatigue** — one of the leading contributors to road accidents in South Africa — through real-time computer vision and image classification using a live webcam feed. No hardware installations required; it runs entirely in the browser.

---

## 🚨 The Problem

Driver fatigue is a silent killer on South African roads. Drowsy drivers experience:
- Slower reaction times
- Reduced situational awareness
- Microsleep episodes behind the wheel

DriveSafe AI aims to detect early warning signs of fatigue and alert drivers before it's too late.

---

## ✨ Features

- 🎥 **Live Webcam Feed** — Captures real-time video directly from the driver's browser
- 🧠 **AI Image Classification** — Detects signs of drowsiness using computer vision models
- ⚡ **Real-Time Alerts** — Instantly warns the driver when fatigue is detected
- 🌐 **Browser-Based** — No installation needed; runs entirely in the browser
- 🔒 **Privacy First** — All processing happens locally; no video data is stored or transmitted

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| AI / ML | TensorFlow.js / Computer Vision |
| Camera Access | WebRTC (getUserMedia API) |
| Classification | Image Classification Model |
| Platform | Browser-based (Chrome recommended) |

---

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Google Chrome recommended)
- A working webcam
- Internet connection (for initial model load)

### Installation

```bash
# Clone the repository
git clone https://github.com/GroupFanTechSticks/drivesafe-ai.git

# Navigate into the project folder
cd drivesafe-ai

# Open in browser
open index.html
```

> Or simply open `index.html` directly in your browser.

### Usage

1. Open the app in your browser
2. Grant webcam access when prompted
3. Position your face clearly in the camera frame
4. The AI will monitor for signs of fatigue in real time
5. An alert will trigger if drowsiness is detected

---

## 🧠 How It Works

```
Webcam Feed → Frame Capture → Image Classification → Fatigue Analysis → Alert System
```

1. **Webcam Feed** — The browser captures live video using the WebRTC API
2. **Frame Capture** — Frames are extracted at regular intervals for analysis
3. **Image Classification** — A trained AI model classifies the driver's state (alert vs. drowsy)
4. **Fatigue Analysis** — The system evaluates eye closure, head position, and facial cues
5. **Alert System** — If fatigue is detected, a real-time audio/visual alert is triggered

---

## 👥 Team — Group Fan Tech Sticks

Developed during **Week 3** of the **Capaciti Tech Career Accelerator AI Bootcamp**.

| Name | Role |
|---|---|
| Team Member | AI / ML Development |
| Team Member | Frontend Development |
| Team Member | Computer Vision |
| Team Member | Testing & QA |

> Update this table with actual team member names and roles.

---

## 🌍 Impact

This project directly addresses road safety in South Africa, where fatigue-related accidents claim thousands of lives annually. DriveSafe AI offers an accessible, low-cost tool that can be deployed on any device with a browser and webcam — no expensive hardware required.

---

## 📄 License

This project was built for educational purposes as part of the Capaciti AI Bootcamp.

---

## 🙏 Acknowledgements

- **Capaciti Tech Career Accelerator** — for providing the platform and mentorship
- **Bootcamp Facilitators & Mentors** — for guidance throughout Week 3
- The open-source AI/ML community for tools and frameworks that made this possible

---

> *"Technology has the power to save lives — DriveSafe AI is our contribution to safer roads in South Africa."*
> — Group Fan Tech Sticks
