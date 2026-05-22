<div align="center">

# ✋ Gesture Control

![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11-blue?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10.13-orange?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)

**Control your music and system volume with hand gestures via webcam**

*No clicks. No keyboard. Just your hands.*

</div>

---

## demo

```
FPS 60                                    unlocked
VOL 74%

R:T+I=vol  pinky=lock  I=pause  5=next  |  L:I=prev
```

---

## gestures

### right hand

| Gesture | Action |
|---------|--------|
| 👍☝️ Thumb + index finger — spread/pinch | Volume up / down |
| ✊ Fist, then raise pinky | Lock / unlock volume |
| ☝️ Index finger only | Play / Pause |
| 🖐 All 5 fingers | Next track |

> **Lock volume:** make a fist first, then raise only the pinky. Pinky alone won't work — the fist position is required.

### left hand

| Gesture | Action |
|---------|--------|
| ☝️ Index finger only | Previous track |

---

## install

> ⚠️ Python **3.10 or 3.11** only. Python 3.12 has DLL issues with torch on Windows.

```bash
# create virtual environment
python -m venv .venv
.venv\Scripts\activate

# install mediapipe (specific version required)
pip install mediapipe==0.10.13

# install the rest
pip install opencv-python numpy pycaw comtypes pynput
```

---

## run

```bash
python gesture_control.py
```

Press **Q** to quit.

---

## how it works

The script uses **MediaPipe Hands** (`mp.solutions.hands`) to detect 21 landmarks on each hand in real time. Based on which fingers are up or down, it maps gestures to system actions:

- **Volume** — distance between thumb tip (landmark 4) and index tip (landmark 8), mapped to system audio range via `pycaw`
- **Lock** — fist position + pinky up toggles volume lock state
- **Media keys** — `pynput` simulates `media_play_pause`, `media_next`, `media_previous`

```
Webcam frame
     |
  MediaPipe
  (21 landmarks per hand)
     |
  Finger state detection
  (up/down per finger)
     |
  Gesture matching
     |
  pycaw / pynput action
```

---

## requirements

| Package | Version |
|---------|---------|
| mediapipe | 0.10.13 |
| opencv-python | latest |
| numpy | latest |
| pycaw | latest |
| comtypes | latest |
| pynput | latest |

---

## troubleshooting

<details>
<summary><b>Gestures fire too fast / too slow</b></summary>

Change `cooldown` at the top of the script:
```python
cooldown = 1.0  # seconds between actions
```
</details>

<details>
<summary><b>Volume jumps around</b></summary>

Your hand is moving too fast. Try holding it steadier, or increase the distance range:
```python
np.interp(dist, [15, 180], ...)  # increase 180 to 220 for less sensitivity
```
</details>

<details>
<summary><b>Hand not detected</b></summary>

Make sure there's enough light. Lower detection confidence if needed:
```python
hands = mp_hands.Hands(min_detection_confidence=0.5, ...)
```
</details>

<details>
<summary><b>AttributeError: 'AudioDevice' has no attribute 'Activate'</b></summary>

```python
# use this instead
interface = devices._dev.Activate(IAudioEndpointVolume._iid_, CLSCTX_ALL, None)
```
</details>

---


## license

MIT

---

<div align="center">

*built because keyboards are overrated*

</div>
