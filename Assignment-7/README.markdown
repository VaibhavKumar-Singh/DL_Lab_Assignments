# Real-Time Object Detection with YOLOv8 in Google Colab

## Overview

This project implements real-time object detection using the YOLOv8 model from the Ultralytics library in a Google Colab environment. It captures live webcam feed, processes frames with YOLOv8 to detect objects, and displays the results with bounding boxes and class labels.

## Requirements

To run this project, you need the following dependencies:

- Python 3.x
- OpenCV (`opencv-python`)
- Ultralytics (`ultralytics`)
- NumPy (`numpy`)
- Pillow (`pillow`)
- Google Colab patches (`google-colab`)

You can install the dependencies using pip:

```bash
pip install ultralytics opencv-python numpy pillow google-colab
```

## Setup

1. **Webcam Access**: The project uses JavaScript to access the user's webcam in Google Colab. Ensure your browser allows webcam access.
2. **YOLOv8 Model**: The pretrained `yolov8s.pt` model is used for object detection. It is automatically loaded by the Ultralytics library.

## Functionality

- **Webcam Capture**: JavaScript code captures frames from the webcam and converts them to base64-encoded images.
- **Image Processing**: Frames are converted to OpenCV format for processing.
- **Object Detection**: The YOLOv8 model detects objects in each frame with a confidence threshold of 0.4.
- **Visualization**: Bounding boxes and class labels with confidence scores are drawn on the frames, using unique colors for different classes.
- **Real-Time Display**: Processed frames are displayed in Google Colab using `cv2_imshow`.

## Usage

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```
2. Navigate to the project directory:

   ```bash
   cd <project-directory>
   ```
3. Run the notebook or script in Google Colab:
   - Execute the cells to install dependencies, load the YOLOv8 model, and start the webcam feed.
   - The script will continuously capture webcam frames, perform object detection, and display the results.
   - Press `q` in the Colab environment to stop the loop (note: this may not work directly in Colab; you may need to interrupt the cell execution).
4. Ensure webcam access is granted in your browser.

## Files

- `main.ipynb`: The main Jupyter notebook containing the code for webcam capture, object detection, and visualization.
- `README.md`: This file, providing an overview and instructions for the project.

## Notes

- The project uses the `yolov8s.pt` model, which is a smaller, faster version of YOLOv8. You can replace it with other YOLOv8 models (e.g., `yolov8m.pt`, `yolov8l.pt`) for different performance/accuracy trade-offs.
- The confidence threshold is set to 0.4. Adjust this value in the code to modify detection sensitivity.
- The project is designed for Google Colab due to the use of `cv2_imshow` and JavaScript-based webcam capture.
- Colors for bounding boxes are generated dynamically based on class IDs to ensure visual distinction.

## Limitations

- Webcam access requires browser permission, and some environments may block it.
- Real-time performance may be limited by hardware or network constraints in Colab.
- The `q` key to exit the loop may not work seamlessly in Colab; you may need to stop the cell manually.
- The YOLOv8 model may not detect all objects accurately, especially in poor lighting or with complex backgrounds.