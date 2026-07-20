# Blue or Not? - Blue Object Detector  🔵

A simple real-time computer vision project that detects and tracks blue-colored objects using your webcam. Built with OpenCV and basic color filtering — no machine learning models required.

## How It Works

1. Captures live video from your webcam
2. Converts each frame from BGR to **HSV** color space (better for isolating specific colors than RGB/BGR)
3. Creates a binary mask that highlights only pixels within the blue color range
4. Cleans up noise in the mask using erosion and dilation
5. Finds the largest blue blob in the frame and draws a bounding box around it

## Requirements

- Python 3.11 (recommended — some newer versions have compatibility issues with certain CV libraries)
- OpenCV (`opencv-python`)
- NumPy

## Installation

```bash
# Create and activate a virtual environment (recommended)
python -m venv cvenv
cvenv\Scripts\activate      # Windows
source cvenv/bin/activate   # macOS/Linux

# Install dependencies
pip install opencv-python numpy
```

## Usage

```bash
python blue_detector.py
```

- Hold up a blue object (pen cap, phone case, blue paper, your brand-new T-shirt, game controller.. etc.) in front of your webcam
- A blue box will be drawn around the largest blue object detected
- Two windows will appear:
  - **Frame** — the live video with detection box
  - **Mask** — shows exactly what the program "sees" as blue (useful for debugging)
- Press **`q`** to quit!

## Tuning

If your blue object isn't being detected well, check the **Mask** window — the object should appear as a solid white blob. If it doesn't:

- **Nothing shows up white** → widen the HSV range in the code:
  ```python
  lower_blue = np.array([100, 100, 50])
  upper_blue = np.array([130, 255, 255])
  ```
  Try lowering the first value (Hue lower bound) or the second/third values (Saturation/Value lower bounds) if your blue is darker, lighter, or a different shade.

- **Too much noise / other colors detected** → narrow the range instead, or increase the `erode`/`dilate` iterations.

## Project Type

Color-based object detection using HSV color space filtering and contour detection — a foundational computer vision technique, no deep learning involved.

## Notes
This project was created for a summer internship task and purely for educational purposes.

- Works best with solid, distinctly blue objects against a non-blue background
- Lighting affects detection — HSV is more lighting-tolerant than RGB, but very dim or very bright environments may still need range adjustments
- Only tracks a single object at a time (the largest blue blob found)
