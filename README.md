# 🎯 Object Detection

Spot-It is an object detection app that identifies and locates objects in images, videos and live webcam feeds. It uses **YOLOv8** for detection and **OpenCV** for image and video processing.

---

## 📁 Project Structure

```
Spot-It/
├── .gitignore
├── README.md
├── requirements.txt        # Python dependencies
├── app.py                  # Web interface (entry point)
├── src/
│   ├── detect.py           # Command-line detection
│   ├── train.py            # Train on a custom dataset
│   └── utils.py            # Drawing and saving helpers
├── models/                 # Model weights (gitignored)
├── data/
│   ├── data.yaml           # Dataset paths and class names
│   ├── images/             # train/ and val/ images
│   └── labels/             # train/ and val/ labels
└── outputs/                # Saved results (gitignored)
```

## 🔹 File Descriptions

| File | Purpose |
|------|---------|
| `app.py` | Streamlit app to upload an image and view detections |
| `src/detect.py` | Runs detection on images, videos or webcam |
| `src/train.py` | Fine-tunes YOLOv8 on your own dataset |
| `src/utils.py` | Draws bounding boxes and saves results |
| `data/data.yaml` | Defines dataset locations and classes |
| `requirements.txt` | Lists the required libraries |

---

## 🔧 Setup

You need Python 3 and pip.

```bash
git clone https://github.com/YOUR_USERNAME/Spot-It
cd Spot-It
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

`requirements.txt`:

```
ultralytics
opencv-python
streamlit
```

---

## ⚙️ How to Run Locally

**Web app**

```bash
streamlit run app.py
```

**Command line**

```bash
python src/detect.py --source path/to/image.jpg
python src/detect.py --source path/to/video.mp4
python src/detect.py --source 0      # webcam
```

**Train on a custom dataset**

```bash
python src/train.py --data data/data.yaml --epochs 50
```

🧩 **Note:** The pretrained `yolov8n.pt` model downloads automatically on first use and recognizes the 80 COCO classes.

---

## 💡 Features

- Object detection in images and videos
- Real-time webcam detection
- Bounding boxes with class names and confidence scores
- Custom model training
- Saving of annotated results

## 🚧 Future Scope

- Object counting and tracking
- Mobile and edge device support
- Voice alerts for detected objects

---

## 🧠 Authors

**Vaishnavi, Malya and Kopal**

---

*"See it. Detect it. Spot-It."*
