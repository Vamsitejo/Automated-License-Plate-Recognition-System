# Automated License Plate Recognition System (ALPR)

An AI-powered **Automated License Plate Recognition (ALPR)** system designed for **public CCTV surveillance**. This project detects vehicle license plates from video streams, extracts plate text using **Google Cloud Vision OCR**, and triggers automated actions such as snapshot storage, backend logging, and optional email alerts.

The system supports **motion-based detection**, **ROI/line-based triggering**, and is optimized for real-world traffic surveillance scenarios.

---

## 🔑 Key Features

* 🚗 **License Plate Detection** using YOLO (ONNX model)
* 🔍 **Accurate OCR** using Google Cloud Vision API
* 🎯 **ROI (Rectangle) & Line Crossing Detection**
* 🎥 Works with **video files, webcams, and CCTV feeds**
* 🧠 **Motion-based filtering** to reduce false detections
* 🗺️ **Indian State Identification** from license plate number
* 📸 **Automatic Snapshot Saving** (blur-filtered)
* 🌐 **Backend API Integration** (Flask)
* ✉️ Optional **Email Alerts** on new plate detection
* 🗂️ Organized snapshot storage (date-wise folders)

---

## 📁 Project Structure

```
Automated-License-Plate-Recognition-System/
│
├── licesnseplate.py              # Main ALPR detection & OCR pipeline
├── licensebackend.py             # Flask backend API to receive events
├── license_plate_detector.onnx   # Trained YOLO license plate model
├── licensevideo.mp4              # Sample input video
│
├── lisnaps/                       # Local snapshots (date-wise folders)
│   └── 05-01-26/
│       └── DL1C_H_8337_Delhi_*.jpg
│
├── backend_snaps/                 # Snapshots received by backend
│   └── DL1C_H_8337_(Delhi)_*.jpg
│
├── outputs/
│   └── licensevideo.mp4           # Processed output video
│
├── apikey.json                    # Google Cloud Vision API key
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Install Dependencies

```bash
pip install opencv-python ultralytics google-cloud-vision flask requests
```

### 2️⃣ Google Cloud Vision Setup

* Create a Google Cloud project
* Enable **Vision API**
* Download service account key as `apikey.json`
* Place it in the project root

```bash
export GOOGLE_APPLICATION_CREDENTIALS="apikey.json"
```

---

## 🚀 How to Run

### 🔹 Start Backend Server

```bash
python licensebackend.py
```

Backend will run at:

```
http://127.0.0.1:5000/plate_event
```

---

### 🔹 Run License Plate Detection

```bash
python licesnseplate.py --mode motion --zone line --mark enable --alert none
```

### Available Arguments

| Argument  | Options                  | Description         |
| --------- | ------------------------ | ------------------- |
| `--mode`  | static / motion          | Detection mode      |
| `--plate` | car / bike / truck / all | Plate type filter   |
| `--zone`  | off / rect / line        | ROI or line trigger |
| `--mark`  | enable / disable         | Draw bounding boxes |
| `--alert` | email / none             | Email notification  |

---

## 🧠 Detection Logic

1. **Motion Detection** filters inactive frames
2. **YOLO Model** detects license plates
3. **Tracking System** avoids duplicate processing
4. **OCR** extracts plate number using Google Vision
5. **Indian State Mapping** is applied
6. **Snapshots Saved** only if image is clear
7. **Event Sent** to backend API
8. **Optional Email Alert** triggered

---

## 📸 Snapshot Handling

* 📂 Saved locally in `lisnaps/DD-MM-YY/`
* 🧹 Blurry images are automatically discarded
* 🖼️ Backend stores final snapshots in `backend_snaps/`

---

## 🌍 Supported Use Cases

* Traffic surveillance
* Toll booth automation
* Parking management
* Law enforcement monitoring
* Smart city infrastructure

---

## 🔐 Security Notes

* Do **NOT** expose `apikey.json`
* Email credentials should be stored as environment variables
* Backend API can be secured using authentication/tokenization

---

## 📌 Future Enhancements

* Multi-camera RTSP support
* Vehicle type classification
* Speed & violation detection
* Database integration
* Web dashboard

---

## 👨‍💻 Author

**Vamsi Tejo**
AI Engineer | Computer Vision | Surveillance Systems

---

⭐ If you find this project useful, consider giving it a star on GitHub!
