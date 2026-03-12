# AI Safety Detection – Helmet & Vest Detection using YOLOv8

This project is a **Computer Vision–based safety monitoring system** that detects whether a person is wearing a **safety helmet and reflective vest** using the **YOLOv8 object detection model**. The system can analyze images, videos, or live camera feeds to identify safety compliance in workplaces such as **construction sites, factories, and industrial environments**.

## 🚀 Features

* Real-time **Helmet Detection**
* Real-time **Safety Vest Detection**
* **Violation Alert System** (Red box for missing safety gear)
* **Green box for fully compliant workers**
* Supports **image, video, and webcam detection**
* Trained using **Ultralytics YOLOv8**

## 🧠 Technology Stack

* **Python**
* **YOLOv8 (Ultralytics)**
* **OpenCV**
* **PyTorch**
* **CUDA (GPU acceleration)**

## 📂 Project Structure

```
project
│
├── dataset
│   ├── train
│   │   ├── images
│   │   └── labels
│   ├── valid
│   │   ├── images
│   │   └── labels
│
├── runs
│   └── detect
│
├── data.yaml
├── train.py
└── detect.py
```

## ⚙️ Model Training

The model was trained using the **YOLOv8 framework** with a custom dataset containing labeled images of workers wearing helmets and safety vests.

Example training command:

```
yolo detect train model=yolov8s.pt data=data.yaml epochs=150 imgsz=640 batch=8
```

## 🎥 Real-Time Detection

The trained model can be used for **live camera monitoring** to detect workers and verify whether they are wearing required safety equipment.

Example detection command:

```
yolo detect predict model=best.pt source=0
```

## 📊 Use Cases

* Construction site monitoring
* Industrial worker safety compliance
* Automated PPE compliance detection
* Smart surveillance systems

## 📌 Future Improvements

* Add **audio alerts for violations**
* Deploy the model on **edge devices (Jetson Nano / Raspberry Pi)**
* Integrate with **web dashboards for monitoring**
* Improve accuracy with **larger datasets**

## 👨‍💻 Author

Developed as part of a **Computer Vision and AI learning project**.

---

⭐ If you find this project useful, consider giving it a **star** on GitHub!
