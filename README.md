 ✋ AI - Virtual - Air - Writing (OpenCV + MediaPipe + AI Hand Tracking)

A real-time **AI-powered Air Writing system** that uses **MediaPipe’s machine-learning hand tracking model** and **OpenCV** to let you draw in the air using your finger — no touch, no stylus.

This project turns your webcam into an **AI gesture-controlled drawing tool**, supporting:

🎨 Multiple Colors
🧽 Eraser Tool
✏️ Finger-based Air Drawing
🧼 Clear Canvas
🤖 AI Hand Tracking
📹 Automatic MP4 Recording

---

## 🚀 AI-Powered Features

* 🤖 **AI Hand Tracking** using MediaPipe (ML-based 21-keypoint finger detection)
* ✋ **Index finger gesture detection** for writing in mid-air
* 🖌️ **AI-driven finger movement smoothing**
* ✏️ Draw on a virtual canvas without touching a surface
* 🧽 **Eraser mode** with thick brush
* 🧼 Clear entire canvas
* 🎨 Multiple pen colors (Red, Green, Blue)
* 🎥 Save real-time drawing + video feed as `.mp4`

---

## 🎮 Controls

| Key           | Action                             |
| ------------- | ---------------------------------- |
| **W**         | Toggle Drawing Mode (ON/OFF)       |
| **E**         | Toggle Eraser Mode                 |
| **C**         | Clear Canvas                       |
| **1 / 2 / 3** | Switch Colors (Red / Green / Blue) |
| **ESC**       | Exit Program                       |

---

## 🛠️ Tech Stack

* **Python 3.x
* **OpenCV** → Video capture + drawing
* **MediaPipe Hands (AI Model)** → ML-based hand landmark detection
* **NumPy**

---

## 📦 Installation

### 1️⃣ Clone the Repo

```bash
git clone https://github.com/niranjan453/ai-virtual-air-writing.git
cd ai-virtual-air-writing
```

### 2️⃣ Install Dependencies

```bash
pip install opencv-python mediapipe
```

---

## ▶️ How to Run

```bash
python main2.py
```

Make sure your **webcam is connected**.

---

## 📁 Output

The system automatically records your session as:

```
air_writing_color_tools1.mp4
```

---

## 🤖 How the AI Works

* MediaPipe uses a **pretrained ML model** to detect **21 finger landmarks**.
* The program extracts landmark **#8 (index finger tip)**.
* Finger movement is converted into drawing strokes on a transparent canvas.
* Canvas + camera feed are merged using `cv2.addWeighted()`.
* AI tracking ensures smooth, stable drawing even with fast movements.



## 🌟 Future Upgrades (AI Features)

* Gesture-based writing (pinch-to-draw, palm-to-erase)
* AI-based handwriting smoothing
* Shape prediction (circle, square, etc.)
* Multi-hand support
* Add CNN/RNN for text recognition

---

## 📜 License

This project is released under the **MIT License**, so you can use and modify it freely.

---

## 👨‍💻 Author

**Niranjan Kumar**


