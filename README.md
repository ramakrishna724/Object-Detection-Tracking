# 🎯 CodeAlpha_ObjectDetectionTracking

A real-time object detection and tracking system. It reads a webcam or video file, detects objects with YOLOv8, assigns each one a persistent tracking ID using Deep SORT, and displays labelled bounding boxes live.

> **CodeAlpha Artificial Intelligence Internship, Task 4: Object Detection and Tracking**

## ✨ Features
- Works with a **webcam** or any **video file**
- Detects 80 everyday object classes (person, car, bottle, laptop, etc.)
- **Deep SORT tracking**: the same object keeps the same ID across frames
- Live display of class label, tracking ID and FPS
- Optionally saves the annotated output video

## 🛠️ Tech Stack
| Purpose | Tool |
|---|---|
| Language | Python 3.9+ |
| Detection | YOLOv8 (Ultralytics) |
| Tracking | Deep SORT (`deep-sort-realtime`) |
| Video and drawing | OpenCV |

## 📁 Project Structure
```
CodeAlpha_ObjectDetectionTracking/
├── main.py            # Detection + tracking pipeline
├── requirements.txt
├── .gitignore
└── README.md
```

## 🚀 Installation & Usage
```bash
git clone https://github.com/<your-username>/CodeAlpha_ObjectDetectionTracking.git
cd CodeAlpha_ObjectDetectionTracking
pip install -r requirements.txt

python main.py --source 0                          # webcam
python main.py --source video.mp4                  # video file
python main.py --source video.mp4 --output out.mp4 # save result
```
Press **q** to quit. The YOLO weights (`yolov8n.pt`) download automatically on the first run.

### Options
| Argument | Default | Description |
|---|---|---|
| `--source` | `0` | Webcam index or video path |
| `--model` | `yolov8n.pt` | YOLO weights (`yolov8s.pt` is more accurate but slower) |
| `--conf` | `0.4` | Minimum detection confidence |
| `--output` | none | Path to save the annotated video |

## 🧠 How It Works
1. OpenCV reads each frame from the webcam or video.
2. YOLOv8 detects objects and returns boxes, classes and confidence scores.
3. Detections are passed to Deep SORT, which matches them with existing tracks and keeps IDs consistent.
4. Confirmed tracks are drawn on the frame with their label and ID, and the frame is displayed (and saved if requested).

## ⚠️ Notes
- A GPU makes it faster, but it also runs on CPU with the small `yolov8n` model.
- Tracking IDs can change if an object is hidden for a long time.

## 🔮 Future Improvements
- Count objects crossing a line
- Filter by specific classes
- Show movement trails

## 👤 Author
**Kopparthi RamaKrishna**, CodeAlpha AI Intern
