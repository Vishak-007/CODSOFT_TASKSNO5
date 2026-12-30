# Task 5 - Face Detection

This program detects faces using the webcam. It draws a green box around every face it finds and shows how many faces are on the screen.

## How it works
- Uses OpenCV's pre-trained Haar Cascade model for face detection
- Each frame from the webcam is converted to grayscale
- `detectMultiScale` finds the faces and a rectangle is drawn around them

## Requirements
```
pip install opencv-python
```

## How to run
```
python face_detection.py
```
Press `q` to close the window.

## What I learned
- Basics of computer vision with OpenCV
- How Haar Cascades are used to detect faces
- Reading frames from a webcam
"# CODSOFT_TASKSNO5" 
