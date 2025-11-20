# **🔥 Fire & Smoke Detection System - Team Tech Trio**

## **Index**

1. [Project Overview](#project-overview)
2. [Team Members](#team-members)
3. [Event & Timeline](#event--timeline)
4. [Problem Statement](#problem-statement)
5. [Technical Approach](#technical-approach)
6. [Dataset Preparation](#dataset-preparation)
7. [Model Architecture](#model-architecture)
8. [Training Pipeline](#training-pipeline)
9. [Demo Application (Gradio)](#demo-application-gradio)
10. [Features](#features)
11. [How to Run the Project](#how-to-run-the-project)
12. [Requirements](#requirements)
13. [Future Enhancements](#future-enhancements)
14. [Applications](#applications)
15. [Acknowledgements](#acknowledgements)

---

## **Project Overview**

Fire accidents are among the most dangerous threats to human life, infrastructure, and the environment. Traditional fire alarm systems often fail due to delayed response, false alarms, and limited coverage.
This project introduces an **AI-powered Fire & Smoke Detection System** using **Computer Vision + YOLOv8** to detect:

* **Fire**
* **Smoke**
* **Fire + Smoke**

The system provides **real-time detection** with bounding boxes and integrates an easy-to-use **Gradio web interface** for deployment.


---

## **Team Members**

**Team Name — *Tech Trio***

* **Karan Dalal (Mentor)**
* **Tanvi Sharma (Team Leader)**
* **Shraddha**
* **Saina**

---

## **Event & Timeline**

This project was designed and developed during **Avinay 2025**, as part of an AI/ML innovation initiative under Logic Society.

---

## **Problem Statement**

Fire and smoke detection systems in many buildings rely on outdated sensor-based models which:

* Trigger frequent false alarms
* Lack real-time image-based detection
* Cannot cover large outdoor/industrial areas
* Do not provide visual understanding of fire spread

To overcome these issues, we propose an **AI-based visual detection model** capable of analyzing images and identifying fire/smoke accurately using deep learning.


---

## **Technical Approach**

Our solution uses:

* **Roboflow** for dataset preparation
* **YOLOv8n** (Ultralytics) for training an object detection model
* **Google Colab** for the training pipeline
* **OpenCV + PIL** for preprocessing
* **Gradio** for deployment of an interactive demo


---

## **Dataset Preparation**

* Custom dataset uploaded using **Roboflow**
* Images labeled for three classes:

  * **Fire**
  * **Smoke**
  * **Fire with Smoke**
* Dataset exported in YOLOv8 format
* Automatically downloaded into the Colab environment for training


---

## **Model Architecture**

We used **YOLOv8n**, a lightweight and fast model optimized for:

* Real-time object detection
* Low latency applications
* High accuracy on small datasets


---

## **Training Pipeline**

Key steps used from the project files:

1. Install Roboflow & Ultralytics
2. Import dataset from Roboflow
3. Train YOLOv8 model with:

   * 30 epochs
   * 640×640 image size
4. Test output & generate predictions


---

## **Demo Application (Gradio)**

A user-friendly **Gradio interface** is implemented for easy testing:

* Upload any image
* Get instant detection
* Bounding boxes for fire/smoke regions
* Uses color-based thresholding + model predictions


---

## **Features**

* ✔️ Real-time detection of **Fire** and **Smoke**
* ✔️ Lightweight YOLOv8 model
* ✔️ Bounding boxes for accurate localization
* ✔️ Gradio-based interactive frontend
* ✔️ Dataset training pipeline included
* ✔️ Extendable for CCTV/real-time video

---

## **How to Run the Project**

### **1. Clone the Repository**

```
git clone <your-repo-link>
cd fire-smoke-detection
```

### **2. Install Dependencies**

```
pip install ultralytics roboflow gradio opencv-python-headless pillow numpy
```

### **3. Run the Gradio Demo**

```
python fire_smoke_demo.py
```

### **4. Train the Model (Optional)**

Use the `.ipynb` notebook uploaded in the repo

```
Copy_of_FIRE_&_SMOKE_DETECTION_MODEL.ipynb
```

---

## **Requirements**

* Python 3.8+
* YOLOv8
* OpenCV
* Gradio
* NumPy, PIL
* Roboflow SDK

---

## **Future Enhancements**

* Integration with live CCTV feeds
* Real-time surveillance dashboard
* Hardware integration using Raspberry Pi / ESP32
* Alert system with SMS or IoT notifications
* Deployment with edge computing (NVIDIA Jetson, Coral TPU)

---

## **Applications**

* 🏭 Industrial Safety
* 🏠 Smart Homes
* 🌲 Forest Fire Detection
* 🚗 Vehicle/Engine fire detection
* 🔥 Public spaces & mall surveillance
* 🏢 Office/warehouse protection

---

## **Acknowledgements**

This project was developed under **Logic Society** during **Avinay 2025**, with guidance from faculty and mentors who supported AI/ML innovation.

Special thanks to:

* **Roboflow** for dataset tools
* **Ultralytics** for YOLOv8
* **Google Colab** for training environment

---

If you want, I can also generate:
✅ A professional **project banner**
✅ A **LICENSE file**
✅ A **folder structure** for your GitHub repo
✅ A **short GitHub bio for Logic Society**
