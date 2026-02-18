# Hand Gesture Finger Counter

## Description
Counts the number of raised fingers in real time using a webcam, MediaPipe hand landmarks, and OpenCV. Displays an overlay image matching the detected finger count and shows a live FPS counter. Built on a reusable `handDetector` class that wraps MediaPipe Hands.

## How It Works
1. Captures live webcam frames
2. `HandDetectionModule.handDetector` detects 21 hand landmarks via MediaPipe
3. Compares fingertip landmark positions to knuckle positions to determine if each finger is up
4. Counts raised fingers and displays the matching overlay image

## Installation
```bash
git clone https://github.com/bucks-hub/hand-gesture-finger-counter
cd hand-gesture-finger-counter
pip install -r requirements.txt
```

### Finger Images Setup
Create a `FingerImages/` folder in the project directory containing 5 images named sequentially (e.g. `1.jpg` through `5.jpg`), one for each finger count (1–5). Update the `folderPath` variable in `fingerCount.py` to point to this folder:

```python
folderPath = "FingerImages"  # update this to your local path
```

## Usage
```python
python fingerCount.py
```

The `HandDetectionModule` can also be used independently in any hand-tracking project:

```python
import HandDetectionModule as htm

detector = htm.handDetector(detectionCon=0.7)
img = detector.findHands(img)
lmList = detector.findPosition(img, draw=False)
# lmList[i] = [id, cx, cy] for each of 21 landmarks
```

## Files
- `fingerCount.py` — Main script: webcam loop, finger counting, overlay display
- `HandDetectionModule.py` — Reusable `handDetector` class wrapping MediaPipe Hands

## Requirements
- Python 3.7+
- opencv-python
- mediapipe
- A webcam

## Notes
- Finger images (1–5) must be provided by the user in a local folder
- The `HandDetectionModule.py` is independently reusable for any MediaPipe hand-tracking project
- Tested with right hand; thumb detection is based on x-axis position

## License
MIT License
