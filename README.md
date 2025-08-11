# 🎯 Yellow Object Detection with OpenCV

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)  
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green.svg) 

---

## 📌 Overview

**Yellow Object Detection with OpenCV** is a real-time computer vision project built in Python that detects and tracks yellow objects from a webcam feed using hue-based filtering. It leverages OpenCV's **HSV color space conversion** to accurately isolate yellow regions and draw bounding boxes around detected areas.

---

## 🚀 Features

✅ Real-time video capture from webcam
✅ HSV-based yellow color filtering
✅ Dynamic bounding box around detected objects
✅ Adjustable color detection thresholds for different lighting conditions

---

## 🛠️ Tech Stack

- **Language:** Python 3.8+
- **Libraries:** OpenCV, NumPy, Pillow

---

## ⚙️ How It Works

The main detection logic is implemented in `main.py` and works as follows:

1.  Captures live video from webcam
2.  Converts frames from BGR → HSV color space
3.  Applies `cv2.inRange()` to isolate yellow
4.  Detects bounding box using Pillow’s `Image.getbbox()`
5.  Draws rectangle around detected object
