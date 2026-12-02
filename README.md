# AirInk

**Draw with hand gestures, using a webcam as your input device.**

AirInk is a Python computer-vision experiment that tracks one hand with MediaPipe and draws smoothed strokes onto an OpenCV canvas. A pinch cycles the drawing color, and a closed fist clears the canvas.

**Stack:** Python 3.11 · OpenCV · MediaPipe · NumPy

## Run locally

The current camera initialization uses macOS's AVFoundation backend. A webcam and permission for your terminal or editor to access the camera are required. Other operating systems need a suitable camera backend in `main.py`.

```bash
git clone https://github.com/AnmolShukla397/AirInk.git
cd AirInk
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

Keep the OpenCV window focused when using keyboard controls.

## Controls

| Input | Action |
| --- | --- |
| Index finger extended, other fingers folded | Draw |
| Thumb and index finger pinched together | Cycle red → blue → green |
| Closed fist | Clear the canvas |
| Escape | Close the application |

Release the pinch before changing colors again. Color changes have a one-second cooldown. The overlay displays the tracked hand skeleton, finger count, active color, and a live frame-rate reading.

## How it works

1. Read and mirror the webcam frame.
2. Detect a single hand and its 21 landmarks with MediaPipe Hands.
3. Map landmark positions into the frame and identify the drawing, pinch, or clearing gesture.
4. Smooth the index-finger position and join successive points with anti-aliased strokes.
5. Composite the canvas with the camera view and draw the control overlay.

`main.py` contains the current application loop. The other Python modules contain separate gesture, shape, text, smoothing, and UI helpers for further experiments.

## Troubleshooting

- **Camera does not open:** allow camera access in macOS settings, close other apps using the camera, and confirm the selected camera index is available.
- **Gesture is unstable:** improve lighting, keep the full hand in view, and use a plain background.
- **A color changes unexpectedly:** separate your thumb and index finger while drawing.

## Current scope

This is a local interaction prototype. It tracks one hand and keeps drawings in memory for the running session. Drawing export, undo, multi-hand controls, and handwriting recognition are not implemented. Performance depends on the webcam, lighting, and hardware; the live FPS display is not a benchmark.
