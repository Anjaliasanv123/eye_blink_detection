# Eye Blink Home Control

A computer vision prototype that lets people with limited mobility control devices using eye blinks.

## How it works
- The webcam captures video frames.
- MediaPipe Face Landmarker finds points around the eyes.
- SciPy distances give the Eye Aspect Ratio (EAR), which shows if the eyes are closed.
- 2 blinks toggle the fan, 3 blinks toggle the light (shown on screen).

## Tech
Python, OpenCV, MediaPipe, SciPy, Google Colab

## Run
Open the notebook in Google Colab, run the cells in order and allow camera access.

## Note
This is a rebuild of a project I worked on earlier. It simulates the fan and light on screen.
