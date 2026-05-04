# 🧍 Posture Detection System

A real-time posture detection system built using **MediaPipe** and **Computer Vision**. It uses your webcam to analyze posture, detect attention and emotions, and provide instant feedback. The system also logs posture data, generates graphs, and tracks improvement over multiple sessions.

---

## 🚀 Features

* 🎯 Real-time posture detection (GOOD / BAD)
* ⚠️ Instant bad posture alerts (popup + sound)
* 🧠 Attention tracking (based on gaze & blinking)
* 🙂 Basic emotion detection
* 📊 Data logging (timestamp, posture, score)
* 📈 Graph generation (score vs time, GOOD vs BAD)
* 📉 Progress tracking across sessions
* 📁 CSV export for analysis

---

## 🛠️ Tech Stack

* HTML, CSS, JavaScript
* MediaPipe (Holistic Model)
* WebRTC (Camera Access)
* Web Notifications API
* Web Audio API

---

## 📦 How to Run

### 🔹 Method 1 (Recommended)

```bash
cd project_folder
python -m http.server 8000
```

Open in browser:

```
http://localhost:8000/posture_detection_system_with_logging.html
```

---

### 🔹 Method 2 (Direct)

* Open the HTML file directly in browser
* (Camera may not work in some browsers due to security restrictions)

---

## 🎥 Usage

1. Click **"Turn On Camera"**
2. Allow camera permissions
3. Click **"New Session"** to start recording
4. Sit normally / slouch / change lighting (for different scenarios)
5. Let it run for 1–2 minutes

---

## 📊 Data Collection

Each session logs:

* Timestamp
* Posture (GOOD / BAD)
* Posture Score (0–100)
* Session ID

---

## 📈 Graphs & Analysis

* Posture Score vs Time
* GOOD vs BAD count per session
* Average posture score
* Improvement tracking

---

## 📁 CSV Export

Click **"Download CSV"** to export data for:

* Excel analysis
* Report submission
* Further visualization

---

## 📌 Observations (Example)

* Posture improved over sessions
* User maintained GOOD posture longer in later sessions
* Slouching resulted in lower posture scores
* Lighting had minor impact on detection accuracy

---

## ⚠️ Common Issues

### Camera not working?

* Allow camera permissions
* Close other apps using camera (Zoom, Meet)
* Run using `localhost` instead of direct file

---

## 💡 Future Improvements

* AI-based posture correction suggestions
* Mobile support
* Cloud data storage
* Personalized posture analytics

---

## 👨‍💻 Authors

ASEP 2 GROUP7 Project

---

## ⭐ If you like this project

Give it a star ⭐ on GitHub!
