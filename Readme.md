
# Anomaly Detection Hackathon Project

This project focuses on detecting anomalies in videos using advanced computer vision techniques. It includes two scenarios: fire detection and theft detection, implemented using the YOLOv8 object detection model and OpenCV for video processing.

## Scenarios

### 1. Fire Detection
The fire detection system processes video frames, detects fire, and highlights the detected regions with bounding boxes. It uses YOLOv8 for object detection.

## Demo Video
Watch the demo video on YouTube to see the system in action:

[![ Demo](https://img.youtube.com/vi/AtcrRrPUqS8/0.jpg)](https://youtu.be/AtcrRrPUqS8)

#### Directory Structure
```
Senario_1_(Fire)/
├── data/
│   └── Fire_1.mp4          # Input video for fire detection
├── utils/
│   └── fireDetect.py       # Python script for fire detection
├── weights/
│   └── yolov8n.pt          # YOLOv8 model weights
└── Readme.md               # Documentation for fire detection
```

#### How to Run
1. Place the input video (`Fire_1.mp4`) in the `data/` directory.
2. Ensure the YOLOv8 model weights (`yolov8n.pt`) are in the `weights/` directory.
3. Run the fire detection script:
   ```bash
   python utils/fireDetect.py
   ```
4. The output video with fire detection will be saved as `output_fire_detection.mp4` in the current directory.

#### Features
- Detects fire in video frames using YOLOv8.
- Highlights detected fire regions with red bounding boxes.
- Saves the processed video with detections.

---

### 2. Theft Detection
The theft detection system processes video frames, tracks objects, and counts specific events. It uses YOLOv8 for object detection and a custom tracker for object tracking.

#### Directory Structure
```
Senario_2_(Theft)/
├── data/
│   └── video1.mp4          # Input video for theft detection
├── src/
│   └── tracker.py          # Object tracking logic
├── utils/
│   └── TheftDetect.py      # Python script for theft detection
├── weights/
│   └── best.pt             # YOLOv8 model weights
│   └── coco1.txt           # Class list for YOLOv8
└── Readme.md               # Documentation for theft detection
```

#### How to Run
1. Place the input video (`video1.mp4`) in the `data/` directory.
2. Ensure the YOLOv8 model weights (`best.pt`) and class list (`coco1.txt`) are in the `weights/` directory.
3. Run the theft detection script:
   ```bash
   python utils/TheftDetect.py
   ```
4. The output will display the processed video with object tracking and event counts.

#### Features
- Detects objects in video frames using YOLOv8.
- Tracks objects across frames using a custom tracker.
- Counts specific events and logs them to a CSV file (`data/count_data.csv`).

---

## Methods Used

### 1. YOLOv8 Object Detection
- **Model**: YOLOv8 is used for detecting objects in video frames.
- **Weights**: Pre-trained weights (`yolov8n.pt` for fire detection and `best.pt` for theft detection) are used for inference.
- **Classes**: The model is configured to detect specific classes relevant to each scenario.

### 2. OpenCV for Video Processing
- **Frame Reading**: OpenCV is used to read video frames.
- **Bounding Boxes**: Detected objects are highlighted with bounding boxes.
- **Video Writing**: Processed frames are saved as an output video.

### 3. Custom Object Tracking (Theft Detection)
- **Tracker**: A custom tracker is implemented to track objects across frames.
- **Event Counting**: Specific events (e.g., crossing a line) are counted and logged.

### 4. Data Logging (Theft Detection)
- **CSV Logging**: Event counts are logged to a CSV file with timestamps using Python's `csv` module.

---

## Requirements

- Python 3.8 or higher
- Required Python libraries:
  - `opencv-python`
  - `ultralytics`
  - `pandas` (for theft detection)
  - `cvzone` (for theft detection)

Install the dependencies using the following command:
```bash
pip install opencv-python ultralytics pandas cvzone
```

---

## Notes

- The input video path, model weights path, and other parameters can be modified in the respective scripts (`fireDetect.py` and `TheftDetect.py`).
- Ensure the video resolution and frame rate are compatible with your system's capabilities.

---

## Acknowledgments

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) for the object detection model.
- OpenCV and CVZone for video processing and tracking.
- Pandas for data handling.
