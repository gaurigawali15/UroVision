# UroVision
UroVision: AI-Based Kidney Stone Detection System UroVision is an advanced deep learning-based system designed to detect kidney stones from medical images. Built using the YOLOv8n object detection model and deployed with Streamlit, this project aims to provide an efficient, real-time diagnostic tool for healthcare professionals.  

---

## 📌 Features

- 🔍 Kidney stone detection using YOLOv8
- 📷 Upload medical images for analysis
- ⚡ Real-time prediction with confidence score
- 🖥️ Interactive Streamlit web interface
- 📊 Displays detected regions with bounding boxes
- 💾 Easy to deploy and use

---

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Framework:** Streamlit
- **Deep Learning Model:** YOLOv8
- **Libraries:**
  - OpenCV
  - Ultralytics
  - NumPy
  - Pillow
  - Matplotlib

---

## 📂 Project Structure

```
UroVision/
│
├── app.py                  # Streamlit application
├── best.pt                 # Trained YOLOv8 model
├── requirements.txt        # Required libraries
├── README.md               # Project documentation
├── images/                 # Sample images
├── outputs/                # Prediction results
└── dataset/                # Training dataset (optional)
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/UroVision.git
```

### Navigate to the project

```bash
cd UroVision
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

---

## 🚀 How It Works

1. Launch the Streamlit application.
2. Upload a kidney CT scan or ultrasound image.
3. The YOLOv8 model analyzes the image.
4. Kidney stones are detected and highlighted.
5. The prediction result is displayed with confidence scores.

---

## 📊 Model

- **Algorithm:** YOLOv8
- **Task:** Object Detection
- **Output:** Kidney stone location with confidence score

---

## 📸 Sample Workflow

```
Upload Image
      │
      ▼
Preprocessing
      │
      ▼
YOLOv8 Model
      │
      ▼
Stone Detection
      │
      ▼
Display Result
```

---

## 📦 Requirements

- Python 3.9+
- Streamlit
- Ultralytics
- OpenCV
- NumPy
- Pillow
- Matplotlib

Install all dependencies using:

```bash
pip install -r requirements.txt
