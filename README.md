# 🧠 YOLO Object Detection with Ultralytics YOLOv8

This project demonstrates how to train and test an **object detection model** using **YOLOv8 (Ultralytics)** in Google Colab.  
It provides an end-to-end workflow — from dataset preparation and training to custom image and video inference.

---

## 🎯 Project Overview

- Train and evaluate a YOLOv8 model on a **custom dataset**.  
- Automatically prepares and splits data into train/validation folders.  
- Supports **real-time inference** on images and videos.  
- Built for **Google Colab** users (easy upload/download workflow).

---

## 📦 Dataset

This project uses a **YOLO-formatted dataset** (images + labels).  
Upload your dataset ZIP (e.g., `dataset.zip`) when prompted in Colab, or host it externally:

> 📁 [Download Dataset (placeholder link)](https://drive.google.com/your-dataset-link)

Expected structure after extraction:

```
dataset/
├── images/
│   ├── train/
│   └── val/
├── labels/
│   ├── train/
│   └── val/
├── classes.txt
└── data.yaml
```

---

## ⚙️ Features

✅ Automatic dataset unzipping and YAML generation  
✅ YOLOv8 training & validation in one notebook  
✅ Image and video inference support  
✅ Real-time output visualization in Colab  

---

## 🚀 Getting Started

### 1️⃣ Clone the repository
```bash
git clone https://github.com/9eek9/YOLO_Object_Detection.git
cd YOLO_Object_Detection
```

### 2️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 3️⃣ Run in Google Colab
Upload the notebook or `.py` script to Colab and execute the cells step-by-step.  
The code handles:
- Dataset upload (`dataset.zip`)
- Model training (`yolov8m.pt` by default)
- Inference on images/videos

---

## 🧩 Training Configuration

Default YOLOv8 training parameters:
```python
model.train(data='data.yaml', epochs=50, imgsz=640, batch=16)
```

Adjust `epochs`, `imgsz`, and `batch` size as needed.  

---

## 📈 Results & Evaluation

After training, results are stored in:
```
runs/detect/train/
runs/detect/predict/
runs/detect/video_upload/
```

You can view metrics, precision-recall curves, and visualize detections directly in Colab.  

---

## 🧠 Example Inference

```python
from ultralytics import YOLO

model = YOLO('runs/detect/train/weights/best.pt')
results = model.predict(source='test_image.jpg', conf=0.3)
results.show()
```

---

## 🧰 Technologies Used

- Python 3.10+  
- Ultralytics YOLOv8  
- OpenCV  
- PyYAML  
- Google Colab  

---

## 🔮 Future Enhancements

- Add support for model export (ONNX, TensorRT).  
- Integrate Streamlit UI for local testing.  
- Automate dataset download from Drive/Kaggle.  

---

## 👩‍💻 Author

**Ei Ei Khaing**  
Graduate Certificate in Artificial Intelligence & Machine Learning  
Fanshawe College | London, Ontario, Canada  

🔗 [LinkedIn](https://www.linkedin.com/in/ei-khaing-42595028)  
💻 [GitHub](https://github.com/9eek9)

---
