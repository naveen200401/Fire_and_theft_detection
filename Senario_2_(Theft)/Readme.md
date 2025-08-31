bash
# Theft Detection using YOLOv8

This project demonstrates theft detection in videos using the YOLOv8 object detection model. The system processes video frames, tracks objects, and counts specific events.

## Directory Structure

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
└── Readme.md               # Project documentation
```

## Requirements

- Python 3.8 or higher
- Required Python libraries:
  - `opencv-python`
  - `ultralytics`
  - `pandas`
  - `cvzone`

Install the dependencies using the following command:

```bash
pip install opencv-python ultralytics pandas cvzone
```

## How to Run

1. Place the input video (`video1.mp4`) in the `data/` directory.
2. Ensure the YOLOv8 model weights (`best.pt`) and class list (`coco1.txt`) are in the `weights/` directory.
3. Run the theft detection script:

```bash
python TheftDetect.py
```

4. The output will display the processed video with object tracking and event counts.

## Features

- Detects objects in video frames using YOLOv8.
- Tracks objects across frames using a custom tracker.
- Counts specific events and logs them to a CSV file (`data/count_data.csv`).

## Notes

- The input video path, model weights path, and class list path can be modified in the `TheftDetect.py` script.
- Ensure the video resolution and frame rate are compatible with your system's capabilities.

## Acknowledgments

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) for the object detection model.
- OpenCV and CVZone for video processing and tracking.
- Pandas for data handling.
```
