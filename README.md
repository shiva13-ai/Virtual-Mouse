# Virtual-Mouse

Control the mouse with hand gestures from a webcam, using Python. It tracks your hands with MediaPipe and turns gestures into cursor movement, clicks, scrolling, and volume and brightness changes.

The GitHub description mentions a web browser, but `main.py` has no browser code. It moves the system cursor, so it works in a browser like any other window.

## Gestures

Gestures come from `main.py`. The "major" hand is the right hand by default and the "minor" hand is the left.

- V sign (index and middle up, apart): move the cursor
- Fist: hold left button down and drag
- After a V sign, bend the middle finger: left click
- After a V sign, show the index finger only: right click
- After a V sign, two fingers up and close together: double click
- Pinch with the minor hand: scroll up/down (move up or down) or sideways (move left or right)
- Pinch with the major hand: volume (move up or down) and brightness (move left or right)

## Tech stack

- Python
- OpenCV (`cv2`), MediaPipe, PyAutoGUI
- pycaw and comtypes for system volume (Windows only)
- screen_brightness_control for brightness
- protobuf, Pillow, tkinter (imported in `main.py`)

## Getting started

The volume code uses pycaw, so this runs on Windows. You need a webcam.

```
pip install opencv-python mediapipe pyautogui pycaw comtypes protobuf screen-brightness-control pillow
```

`main.py` only defines functions and has no entry point, so start it from Python:

```
python -c "import main; main.runvirtualmouse()"
```

A window called "Gesture Controller" shows the camera feed with the hand landmarks drawn on it. Press Enter in that window to quit.

## Notes

- `pyautogui.FAILSAFE` is set to `False`, so moving the cursor into a screen corner will not stop the script.
- `stopvirtualmouse()` creates a new controller instead of stopping the running one, so it does not work as a stop function.
