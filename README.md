# 🦺 Smart Helmet Detection System using YOLOv8

![Python](https://img.shields.io/badge/Python-3.10-blue.svg)
![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-red.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## 📌 Project Overview

The **Smart Helmet Detection System** is a computer vision project developed to improve workplace safety by automatically detecting whether construction workers are wearing safety helmets.

This project uses the **YOLOv8 (You Only Look Once Version 8)** object detection model to identify:

- 👷 Person
- 🪖 Helmet

The trained model can perform real-time helmet detection on images and videos with high accuracy, making it suitable for industrial safety monitoring.

---

# 🎯 Objectives

The primary objectives of this project are:

- Detect workers in construction environments.
- Detect whether a worker is wearing a safety helmet.
- Improve workplace safety using Artificial Intelligence.
- Demonstrate real-time object detection using YOLOv8.
- Build an intelligent surveillance system.

---

# 🚀 Features

✅ Real-time helmet detection

✅ Object detection using YOLOv8

✅ Image prediction

✅ Video prediction

✅ High detection accuracy

✅ Deep Learning based solution

✅ Easy to customize for other safety equipment

---

# 🛠 Technologies Used

| Technology | Purpose |
|------------|----------|
| Python | Programming Language |
| YOLOv8 | Object Detection Model |
| Ultralytics | YOLOv8 Framework |
| OpenCV | Image Processing |
| NumPy | Numerical Computing |
| Matplotlib | Visualization |
| Google Colab | Model Training |
| Jupyter Notebook | Development Environment |

---

<img width="1076" height="631" alt="image" src="https://github.com/user-attachments/assets/3e42063d-5988-49f9-8925-2d7d0c0694c9" />



# 📊 Dataset

The dataset contains images of construction workers with and without safety helmets.

Dataset includes:

- Training Images
- Validation Images
- Testing Images

The images are annotated using the YOLO annotation format.

**Dataset Classes**

| Class ID | Class Name |
|-----------|-------------|
| 0 | Helmet |
| 1 | Person |



# ⚙ Installation

Clone the repository

```bash
git clone https://github.com/YourUsername/Smart-Helmet-Detection-System.git
```

Move into the project directory

```bash
cd Smart-Helmet-Detection-System
```

Install the required packages

```bash
pip install -r requirements.txt
```

---

# 📦 Required Libraries

```
ultralytics
opencv-python
numpy
matplotlib
torch
torchvision
pandas
```

Install all libraries

```bash
pip install -r requirements.txt
```

---

# ▶ Running the Project

Open Jupyter Notebook

```bash
jupyter notebook
```

Open

```
Smart_Helmet_Detection_System.ipynb
```

Run all cells sequentially.

---

# 🧠 Model

This project uses:

**YOLOv8**

Advantages of YOLOv8:

- Faster inference
- Better accuracy
- Lightweight architecture
- State-of-the-art object detector
- Easy deployment

---

# 🔄 Workflow

```
Dataset
     │
     ▼
Image Annotation
     │
     ▼
Data Preprocessing
     │
     ▼
YOLOv8 Training
     │
     ▼
Model Evaluation
     │
     ▼
Prediction
     │
     ▼
Helmet Detection
```

---

# 📈 Model Training

Training was performed using the Ultralytics YOLOv8 framework.

Example command:

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")

model.train(
    data="data.yaml",
    epochs=50,
    imgsz=640
)
```

---

# 📊 Model Evaluation

The model was evaluated using standard object detection metrics:

- Precision
- Recall
- mAP@0.5
- mAP@0.5:0.95

These metrics help determine the overall detection performance.

---

# 🖼 Results

## Input Image



```
<img width="1505" height="660" alt="hh" src="https://github.com/user-attachments/assets/77e24661-1c33-4798-bd5a-9e3504bcb0cd" />

<img width="1600" height="796" alt="helmet " src="https://github.com/user-attachments/assets/8700e2ff-c29e-4eef-9952-9c2ae66d97ec" />
```

---

## Detection Result

(Add Screenshot Here)

```
images/output.jpg
```

---

## Training Results

(Add Screenshot)

```
images/results.png
```

---

## Confusion Matrix

(Add Screenshot)

```
images/confusion_matrix.png
```

---

# 📈 Future Improvements

Possible future enhancements include:

- Real-time CCTV monitoring
- Live webcam detection
- Mobile application
- Edge AI deployment
- Helmet color detection
- Vest detection
- Worker tracking
- Safety violation alerts
- Email notifications
- Cloud deployment

---

# 💡 Applications

- Construction Sites
- Mining Industry
- Manufacturing Plants
- Industrial Safety
- Smart Surveillance
- Factory Monitoring
- Occupational Safety Systems

---

# 📚 References

1. Ultralytics YOLOv8 Documentation

https://docs.ultralytics.com/

2. OpenCV Documentation

https://opencv.org/

3. PyTorch Documentation

https://pytorch.org/

---

# 🤝 Contributing

Contributions are welcome!

If you'd like to improve this project:

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

# 👨‍💻 Author

**Arslan Ali**

M.Sc. Mathematics with Data Science

Technical University of Darmstadt

Germany

GitHub:
https://github.com/YourUsername

LinkedIn:
(Add Your LinkedIn URL)

---

# ⭐ Support

If you found this project helpful,

⭐ Please give this repository a Star.

It motivates further development and helps others discover the project.

---

# 📜 License

This project is licensed under the MIT License.

You are free to use, modify, and distribute this project for educational and research purposes.

---

## 🙏 Acknowledgements

Special thanks to:

- Ultralytics Team
- OpenCV Community
- PyTorch Team
- Technical University of Darmstadt
- Open Source Community

for providing excellent tools and resources that made this project possible.
