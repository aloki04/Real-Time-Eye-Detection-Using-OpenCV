# Real-Time Eye Detection Using OpenCV

## Project Overview
This project implements a real-time eye detection system using Python and OpenCV.

It uses the Haar Cascade Classifier to detect eyes from live webcam video and highlights detected eyes using rectangular bounding boxes.

## Technologies Used
- Python
- OpenCV
- Haar Cascade Classifier
- Jupyter Notebook

## Key Features
- Real-time eye detection using a webcam.
- Eye detection using Haar Cascade.
- Grayscale image conversion.
- Eye highlighting using rectangular bounding boxes.
- Live video processing.

## Project Workflow
1. Import OpenCV.
2. Load the Haar Cascade eye detection model.
3. Initialize the webcam.
4. Capture video frames.
5. Flip the video frame.
6. Convert frames from BGR to grayscale.
7. Detect eyes using detectMultiScale().
8. Draw rectangles around detected eyes.
9. Display the processed video.

## How to Run

Install OpenCV:

```bash
pip install opencv-python
```

Download `haarcascade_eye.xml` and place it in the project directory.

Run:

```bash
python eye_detection_cam.py
```

Press `q` to exit the webcam window.

## Learning Outcomes
- Understanding Computer Vision.
- Working with OpenCV.
- Understanding Haar Cascade Classifiers.
- Real-time video processing.
- Eye detection using image processing.

## Future Improvements
- Combine face and eye detection.
- Improve detection under different lighting conditions.
- Explore deep learning-based eye detection.
