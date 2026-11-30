# AI-Assisted Touchless Human-Computer Interaction (HCI) System for Assistive Technology

A final-year B.E. Computer Science and Engineering project developed at UIET, Panjab University, Chandigarh.

## Project Overview

This project enables users to interact with a computer through hand gestures captured using a standard webcam, without physically operating a mouse.

The system combines AI-assisted hand tracking, geometric gesture recognition, adaptive cursor smoothing, and operating-system-level mouse control. A Streamlit-based dashboard provides an interactive interface for system operation and real-time monitoring.

The project serves as a functional prototype for touchless interaction with potential applications in assistive technology.

## Key Features

- Real-time hand tracking using 21 hand landmarks.
- Gesture-based cursor movement and mouse operations.
- Adaptive Exponential Moving Average (EMA) smoothing and cursor deadband for improved stability.
- Finite State Machine (FSM) for gesture recognition and interaction state management.
- Gesture stability and hold-duration mechanisms to reduce unintended actions.
- Pause and resume functionality.
- Safe mouse-button release during hand-tracking loss while dragging.
- Interactive Streamlit dashboard with live monitoring and interaction statistics.

## System Architecture

![System Architecture](system_architecture.png)

### Processing Pipeline

Webcam Capture → Frame Preprocessing → Hand Landmark Detection → Gesture Recognition → Cursor Mapping and Smoothing → Mouse Action Execution

## Gesture Mapping

| Hand Gesture | Computer Action |
|---|---|
| Move the index finger | Cursor movement |
| Thumb and index-finger pinch | Left-click |
| Thumb and middle-finger pinch and hold | Right-click |
| Extend index and pinky fingers while folding middle and ring fingers | Double-click |
| Sustain the thumb-index pinch | Click and drag |
| Bring index and middle fingers close and move vertically | Scroll |
| Hold a closed fist | Pause / Resume |

## Streamlit Dashboard

The dashboard provides the following features:

- Start and Stop controls.
- Live camera feed with hand landmarks and FPS.
- Real-time system status and interaction state.
- Gesture interaction counters.
- Operating instructions and gesture guide.
- System parameters and technical details.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Webcam capture and image processing |
| MediaPipe Hands | AI-assisted hand detection and landmark tracking |
| PyAutoGUI | Operating-system-level mouse control |
| NumPy | Numerical operations |
| Streamlit | Interactive dashboard development |
| Pillow (PIL) | Image processing and display |

## Project Structure

```text
Final_Year_Project/
├── Actual_Dashboard.py
├── config.py
├── hand_tracker.py
├── gestures.py
├── cursor_controller.py
├── visualizer.py
├── main.py
├── system_architecture.png
├── requirements-lock.txt
├── .gitignore
└── README.md
```

| Module | Description |
|---|---|
| `Actual_Dashboard.py` | Streamlit interface and system integration |
| `config.py` | System parameters, thresholds and timing conditions |
| `hand_tracker.py` | Webcam capture and hand landmark detection |
| `gestures.py` | Gesture recognition and FSM-based state management |
| `cursor_controller.py` | Coordinate mapping, smoothing and mouse operations |
| `visualizer.py` | Landmark visualisation, interaction state and FPS |
| `main.py` | Alternative OpenCV-based application entry point |

## Installation and Execution

### Prerequisites

- Python 3.11 (developed and tested using Python 3.11.9)
- Windows operating system
- Integrated or external webcam

### 1. Clone the repository

```bash
git clone https://github.com/vaibhav-1616/Final_Year_Project.git
cd Final_Year_Project
```

### 2. Create and activate a virtual environment

```powershell
py -3.11 -m venv .venv311
.\.venv311\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
python -m pip install -r requirements-lock.txt
```

### 4. Run the Streamlit application

```powershell
python -m streamlit run Actual_Dashboard.py
```

### 5. Start interacting

- Position your hand within the webcam's field of view.
- Ensure sufficient lighting.
- Click **Start System** on the dashboard.
- Perform the supported hand gestures.
- Click **Stop System** before closing the application.

## Testing and Limitations

The system has been functionally tested for cursor movement, mouse operations, pause/resume, dashboard controls and interaction statistics.

Performance may vary depending on lighting conditions, camera quality, hand orientation and gesture accuracy.

The system is an assistive technology prototype and has not been clinically validated.

## Future Scope

- Adaptive gesture thresholds and personalised calibration.
- Improved tracking under variable lighting conditions.
- Further optimisation of cursor stability and responsiveness.
- Multimodal interaction through voice and eye-based controls.
- Quantitative testing and accessibility evaluation with diverse users.

## Project Team

- Priyanshu Singh
- Shubham
- Vaibhav Saini

**Project Guide:** Dr. Ravreet Kaur

Department of Computer Science and Engineering  
University Institute of Engineering & Technology (UIET)  
Panjab University, Chandigarh
