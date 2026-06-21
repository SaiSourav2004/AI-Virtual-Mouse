# 🖱️ AI Virtual Mouse

> Current Release: Version 2.0

**Real-Time Computer Vision System for Hands-Free Desktop Control**

---

## 📖 Project Overview

AI Virtual Mouse is a real-time Computer Vision application that enables users to control their computer mouse using hand gestures instead of a physical mouse.

Built using Python, OpenCV, MediaPipe, and PyAutoGUI, the system detects and tracks 21 hand landmarks in real time and converts hand movements into mouse actions such as cursor movement, clicking, scrolling, and drag-and-drop operations.

Version 2 introduces improved gesture detection, better error handling, performance monitoring, and a cleaner user interface while keeping the project beginner-friendly and easy to understand.

---

## ✨ Features

* 🖐 Real-Time Hand Tracking using MediaPipe
* 🖱 Cursor Movement using Index Finger
* 👆 Left Click Gesture
* 👉 Right Click Gesture
* 🤏 Drag & Drop Gesture
* 🔄 Scroll Up / Down Gesture
* 📊 FPS Counter
* 🎯 Gesture Status Display
* 🛡 Error Handling for Stable Execution
* 🎥 Video Recording
* 📸 Frame Capture
* 🌐 Streamlit Dashboard
* 📐 Scale-Invariant Gesture Detection

---

## 🛠 Technologies Used

| Technology | Purpose                            |
| ---------- | ---------------------------------- |
| Python     | Core Programming Language          |
| OpenCV     | Video Capture and Image Processing |
| MediaPipe  | Hand Landmark Detection            |
| PyAutoGUI  | Mouse Control                      |
| Streamlit  | Dashboard Interface                |
| NumPy      | Mathematical Operations            |

---

## 🖐 Supported Gestures

| Action           | Gesture               |
| ---------------- | --------------------- |
| Cursor Movement  | Move Index Finger     |
| Left Click       | Thumb + Index Finger  |
| Right Click      | Thumb + Middle Finger |
| Drag & Drop      | Thumb + Ring Finger   |
| Scroll Up / Down | Thumb + Pinky Finger  |

---

## 🏗 Project Workflow

### Step 1: Capture Webcam Feed

The webcam continuously captures frames in real time.

### Step 2: Frame Processing

Frames are resized and flipped for a mirror-like experience.

### Step 3: Hand Landmark Detection

MediaPipe detects 21 hand landmarks.

### Step 4: Gesture Recognition

Specific finger combinations are analyzed to identify gestures.

### Step 5: Mouse Action Execution

Detected gestures are converted into mouse actions using PyAutoGUI.

### Step 6: Display & Monitoring

The system displays:

* FPS Counter
* Gesture Status
* Hand Landmarks
* UI Overlay

### Step 7: Recording & Storage

Frames and videos can be stored for later review.

---

## 🏗 Architecture & Design Decisions

### Scale-Invariant Gesture Detection

Many beginner projects use fixed pixel distances to detect gestures.

This approach fails when the user's hand moves closer to or farther from the webcam.

To improve reliability, gesture detection is based on the ratio between finger distances and overall hand size, making gesture recognition more consistent.

### Improved Processing Pipeline

Hand detection is performed before any visual effects are applied.

This helps MediaPipe receive clearer image data and improves tracking accuracy.

### Error Handling

PyAutoGUI exceptions are handled to prevent unexpected application crashes and provide a smoother user experience.

---

## 📁 Folder Structure

```text
AI-Virtual-Mouse/
│
├── src/
│   ├── camera_controller.py
│   ├── frame_processor.py
│   ├── frame_saver.py
│   ├── gesture_detector.py
│   ├── hand_tracker.py
│   ├── utils.py
│   ├── video_recorder.py
│   └── virtual_mouse.py
│
├── models/
│   └── hand_landmarker.task
│
├── captured_frames/
├── saved_videos/
│
├── app.py
├── streamlit_app.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/SaiSourav2004/AI-Virtual-Mouse.git
cd AI-Virtual-Mouse
```

### Create Virtual Environment

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Mac/Linux:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run Project

### Run Virtual Mouse

```bash
python app.py
```

### Run Streamlit Dashboard

```bash
streamlit run streamlit_app.py
```

Press **ESC** to close the webcam window.

---

## 🚀 Version 2 Improvements

Compared to the initial version, Version 2 includes:

* Scale-Invariant Gesture Detection
* FPS Monitoring
* Gesture Status Display
* Better UI Overlay
* Improved Error Handling
* Cleaner Gesture Logic
* Improved User Experience

---

## 🎯 Challenges Faced

### Gesture Accuracy

Fixed-distance gesture detection became unreliable when hand positions changed.

This was improved by using hand-size-based ratios for gesture recognition.

### Tracking Stability

Hand tracking performance improved by processing frames before applying visual effects.

### Application Stability

Error handling was added to prevent unexpected interruptions during mouse control operations.

---

## 📚 Key Learnings

* Computer Vision Fundamentals
* Real-Time Video Processing
* MediaPipe Hand Tracking
* Gesture Recognition Logic
* OpenCV Integration
* Human-Computer Interaction (HCI)
* Python Project Structuring
* Error Handling and Debugging

---

## 🔮 Future Enhancements

* Screenshot Gesture
* Volume Control Using Hand Gestures
* Custom Gesture Mapping
* Enhanced Cursor Smoothing
* Improved Dashboard Analytics
* Multi-Hand Support

---

## 🤝 Conclusion

AI Virtual Mouse demonstrates how Computer Vision can be used to create practical Human-Computer Interaction systems.

The project combines OpenCV, MediaPipe, and PyAutoGUI to provide a hands-free mouse control experience while showcasing real-time hand tracking, gesture recognition, and software engineering fundamentals.

This project helped strengthen my understanding of Computer Vision, real-time processing, gesture recognition, and application development using Python.
