# Football Detection Model (YOLOv11)

An advanced computer vision application that detects football elements (players, footballs, etc.) in images and videos using the YOLOv11 object detection model. This project features an interactive web interface built with [Streamlit](https://streamlit.io/).

## 🚀 Features

- **Image Detection**: Upload images (JPG, PNG, WEBP) to detect objects with bounding boxes.
- **Video Detection**: Process video files (MP4, AVI, MKV) frame-by-frame with real-time visualization.
- **Interactive UI**: Adjust confidence thresholds dynamically via the sidebar.
- **Downloadable Results**: Save processed images with detections directly to your device.
- **GPU Acceleration**: Utilizes PyTorch and CUDA (if available) for faster inference.

## 🛠️ Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mahnouor1/Football-Detection-Model-YOLOv11.git
   cd Football-Detection-Model-YOLOv11
   ```

2. **Install Dependencies:**
   Ensure you have Python 3.8+ installed. Then runs:
   ```bash
   pip install -r requirements.txt
   ```

## ⚙️ Setup

⚠️ **Important: Model Weights Required**

The application expects a trained YOLO model file at this specific path:
`weight/bestt.pt`

Please ensure you place your trained `.pt` file in a `weight` directory in the project root before running the app. You can train your own model using the provided notebook `FOOTBALL_DETECTION_FINAL_PROJECT.ipynb`.

## 🖥️ Usage

Run the Streamlit application:

```bash
streamlit run appp.py
```

The app will open in your default browser (usually at `http://localhost:8501`).

## 📂 Project Structure

- `appp.py`: Main Streamlit application script.
- `FOOTBALL_DETECTION_FINAL_PROJECT.ipynb`: Jupyter notebook used for training and experimenting with the YOLO model.
- `requirements.txt`: List of Python dependencies.
- `weight/`: Directory where the model weights (`bestt.pt`) should be stored.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.