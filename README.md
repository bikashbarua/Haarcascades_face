# Real-Time Face Detection using OpenCV

This project implements real-time face detection using OpenCV and a pre-trained Haar Cascade classifier.
The system captures live video from a webcam and detects human faces in real-time.

---

## Overview

- Uses OpenCV's built-in Haar Cascade classifier
- Captures video from webcam
- Detects faces frame-by-frame
- Draws bounding boxes around detected faces
- Press 'q' to exit

---

## How It Works

1. Load pre-trained Haar Cascade model
2. Capture video stream using OpenCV
3. Convert frames to grayscale
4. Detect faces using `detectMultiScale`
5. Draw bounding boxes around detected faces
6. Display processed frame in real-time

---

## Detection Pipeline

Webcam Input  
Convert to Grayscale  
Haar Cascade Face Detection  
Draw Bounding Box  
Display Output

## 📸 Output
<p align="center">
  <img src="ss.png" width="500"/>
</p>
