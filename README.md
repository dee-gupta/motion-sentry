# DIY Home Motion Sentry 🚨

## Project Overview
A real-time motion detection backend and monitoring dashboard that utilizes a MacBook's integrated FaceTime HD camera. 

This project serves as a hands-on exploration of Computer Vision (OpenCV), Real-Time Communication (WebSockets), and modern Full-Stack development.

## 🛠 Technical Stack
- **Backend:** Python 3.x, OpenCV (`cv2`), FastAPI (for API and WebSockets)
- **Frontend:** React, TypeScript, Vite
- **Hardware Target:** MacBook Pro M4 Pro (macOS) using the built-in FaceTime HD camera (Hardware Port 0).

## 🧠 Core Requirements & Logic

### 1. Backend (Python / OpenCV / FastAPI)
- **Stream Capture:** Access the built-in camera via `cv2.VideoCapture(0)`.
- **Motion Detection Algorithm:**
  1. Capture frame and convert to **Grayscale**.
  2. Apply **Gaussian Blur** to reduce noise.
  3. Maintain a **Static Background Frame** (reference frame).
  4. Compute the **Absolute Difference** (Delta Frame) between the reference and the current frame.
  5. Apply a **Threshold** to highlight significant pixel changes.
  6. Find **Contours** in the thresholded frame to identify moving objects.
- **Data Export:** Emit a JSON payload via WebSocket whenever motion is detected: `{"motion": true, "timestamp": "ISO-8601"}`.
- **Optimization:** Process every *N-th* frame to leverage M4 Pro efficiency and keep CPU load low. Implement a tunable sensitivity threshold.

### 2. Frontend (React / TypeScript / Vite)
- **WebSocket Client:** Connect to the FastAPI backend.
- **Dashboard UI:**
  - **Live Status Indicator:** Display current state (e.g., "🟢 Scanning" vs. "🔴 MOTION DETECTED").
  - **Event Log:** A table or list rendering past motion events with timestamps.

## 🤖 Context for AI Coding Agents
If you are an AI coding agent assisting with this repository, please adhere to the following implementation phases. Update the checkboxes as we complete them.

- [x] **Phase 1: Project Initialization** (Git, Python venv, Vite React-TS setup)
- [ ] **Phase 2: Backend OpenCV Setup** (Handle macOS camera privacy permissions, write basic frame capture loop)
- [ ] **Phase 3: Motion Detection Logic** (Implement the background subtraction and contour logic)
- [ ] **Phase 4: FastAPI WebSocket Bridge** (Wrap the OpenCV loop in a FastAPI background task and broadcast events)
- [ ] **Phase 5: Frontend Dashboard** (Build the React UI and establish the WebSocket connection)

