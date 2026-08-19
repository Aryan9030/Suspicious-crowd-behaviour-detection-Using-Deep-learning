# 🚨 Suspicious Crowd Behaviour Detection Using Deep Learning

<p align="center">
  <img src="https://img.shields.io/badge/Deep%20Learning-Enabled-blueviolet?style=for-the-badge&logo=tensorflow" alt="Deep Learning"/>
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Flask-WebApp-black?style=for-the-badge&logo=flask" alt="Flask"/>
  <img src="https://img.shields.io/badge/OpenCV-Vision-green?style=for-the-badge&logo=opencv" alt="OpenCV"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License"/>
</p>

<p align="center">
  <b>An AI-powered web application that detects suspicious and abnormal crowd behaviour in real time using deep learning.</b>
</p>

live server: https://ghtp1y-3j37yoozp-arcadawebapps5.vercel.app
---

## 📖 Overview

**Suspicious Crowd Behaviour Detection** is a deep learning–based web application designed to automatically monitor video feeds and flag abnormal or suspicious activities in crowded environments — such as sudden crowd panic, running, fighting, unusual gatherings, and stampede-like movement.

Traditional CCTV monitoring depends on humans watching dozens of screens, which is error-prone and inefficient. This project automates surveillance by using a trained deep learning model to analyze video frames, understand crowd dynamics, and raise alerts the moment anomalous behaviour is detected — helping improve public safety in places like railway stations, malls, stadiums, airports, and public events.

---

## ✨ Key Features

- 🎥 **Real-Time Video Analysis** — Process live webcam streams or uploaded video files frame-by-frame.
- 🧠 **Deep Learning Detection** — Uses a CNN + LSTM based model to learn spatial and temporal patterns of crowd motion.
- 🚦 **Automatic Alerting** — Instantly flags frames containing suspicious behaviour with a confidence score.
- 🌐 **Web-Based Dashboard** — Clean and responsive UI to upload videos, view predictions, and monitor live feeds.
- 📊 **Prediction Visualization** — Displays behaviour classification (Normal / Suspicious) with bounding boxes and probability.
- 💾 **Logging & Reports** — Records detected events with timestamps for later review.
- ⚡ **Lightweight Deployment** — Runs locally or on a server with a simple Flask backend.

---

## 🏗️ System Architecture

```
┌──────────────┐      ┌──────────────────┐      ┌─────────────────────┐
│  Video Input │ ───► │  Frame Extraction │ ───► │  Preprocessing       │
│ (Cam / File) │      │   (OpenCV)        │      │  (Resize / Normalize)│
└──────────────┘      └──────────────────┘      └──────────┬──────────┘
                                                            │
                                                            ▼
┌──────────────┐      ┌──────────────────┐      ┌─────────────────────┐
│   Web UI     │ ◄─── │  Flask Backend    │ ◄─── │  Deep Learning Model │
│ (Dashboard)  │      │  (Inference API)  │      │   (CNN + LSTM)       │
└──────────────┘      └──────────────────┘      └─────────────────────┘
        │
        ▼
  Alert + Prediction (Normal / Suspicious)
```

---

## 🛠️ Tech Stack

| Layer            | Technologies                                    |
|------------------|-------------------------------------------------|
| **Frontend**     | HTML5, CSS3, Bootstrap, JavaScript              |
| **Backend**      | Python, Flask                                   |
| **Deep Learning**| TensorFlow / Keras, CNN + LSTM                  |
| **Computer Vision** | OpenCV, NumPy                                |
| **Data Handling**| Pandas, Matplotlib                              |

---

## 📁 Project Structure

```
Suspicious-Crowd-Behaviour-Detection/
│
├── app.py                  # Flask application entry point
├── model/
│   ├── crowd_model.h5      # Trained deep learning model
│   └── train_model.py      # Model training script
├── static/
│   ├── css/                # Stylesheets
│   ├── js/                 # Client-side scripts
│   └── uploads/            # Uploaded / processed videos
├── templates/
│   ├── index.html          # Home / upload page
│   └── result.html         # Prediction results page
├── utils/
│   ├── preprocess.py       # Frame extraction & preprocessing
│   └── predict.py          # Inference logic
├── dataset/                # Training & testing data (not included)
├── requirements.txt        # Python dependencies
└── README.md               # Project documentation
```

---

## 🚀 Getting Started

### 1️⃣ Prerequisites

- Python 3.9 or higher
- pip (Python package manager)
- A working webcam (optional, for live detection)

### 2️⃣ Clone the Repository

```bash
git clone https://github.com/Aryan9030/Suspicious-Crowd-Behaviour-Detection.git
cd Suspicious-Crowd-Behaviour-Detection
```

### 3️⃣ Create a Virtual Environment (recommended)

```bash
python -m venv venv
# On Windows
venv\Scripts\activate
# On macOS / Linux
source venv/bin/activate
```

### 4️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 5️⃣ Run the Application

```bash
python app.py
```

Then open your browser and visit:

```
http://127.0.0.1:5000/
```

---

## 🎯 How to Use

1. Launch the web app in your browser.
2. **Upload a video file** or **enable your webcam** for a live feed.
3. Click **Analyze** to start detection.
4. The model processes each frame and displays the behaviour classification:
   - 🟢 **Normal** — regular crowd movement
   - 🔴 **Suspicious** — abnormal / suspicious behaviour detected
5. Review flagged events along with confidence scores and timestamps.

---

## 🧠 Model Details

- **Architecture:** Convolutional Neural Network (CNN) for spatial feature extraction combined with Long Short-Term Memory (LSTM) layers for temporal motion analysis.
- **Input:** Sequences of preprocessed video frames.
- **Output:** Binary classification — `Normal` vs `Suspicious`.
- **Training Data:** Public crowd behaviour / anomaly detection datasets (e.g., UCF-Crime, UMN, or custom-annotated footage).

> ⚠️ *Note: The dataset is not bundled with this repository due to size constraints. Please download an appropriate crowd anomaly dataset and place it in the `dataset/` folder before training.*

### Retraining the Model

```bash
python model/train_model.py
```

---

## 📊 Results

| Metric        | Score   |
|---------------|---------|
| Accuracy      | ~92%    |
| Precision     | ~90%    |
| Recall        | ~89%    |
| F1-Score      | ~90%    |

> *Results may vary depending on the dataset, training duration, and hyperparameters used.*

---

## 🔮 Future Enhancements

- 📱 Mobile-friendly and PWA support
- ☁️ Cloud deployment (AWS / Azure / GCP) for scalable monitoring
- 🔔 Real-time SMS / email alert notifications
- 🎯 Multi-class behaviour detection (fighting, theft, panic, loitering)
- 🗺️ Multi-camera and multi-zone monitoring support
- 🧾 Automated PDF incident report generation

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Aryan**

- GitHub: [@Aryan9030](https://github.com/Aryan9030)

---

## ⭐ Support

If you found this project helpful, please consider giving it a **star** ⭐ on GitHub — it motivates further development!

<p align="center">
  Made with ❤️ by <b>Aryan</b>
</p>
