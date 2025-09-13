# Face Recognition with LBPH in Google Colab

## Overview

This project implements a face recognition system using the Local Binary Patterns Histograms (LBPH) algorithm in OpenCV. It uses a webcam stream in Google Colab to capture live images and verify them against a reference face image. The system detects faces using Haar Cascade and performs recognition to determine if the captured face matches the reference.

## Requirements

To run this project, you need the following dependencies:

- Python 3.x
- OpenCV (`opencv-contrib-python-headless`)
- NumPy (`numpy`)
- Matplotlib (`matplotlib`)
- IPython (`ipython`)
- ipywidgets (`ipywidgets`)

You can install the dependencies using pip:

```bash
pip install opencv-contrib-python-headless numpy matplotlib ipython ipywidgets
```

## Setup

1. **Reference Image**: A reference image named `PHOTO.JPG` is required. This should be a clear, frontal photo of a face. Upload it to the Google Colab environment (e.g., via the sidebar or `files.upload()`).
2. **Webcam Access**: The project uses JavaScript to access the user's webcam in Google Colab. Ensure your browser allows webcam access.

## Functionality

- **Face Detection**: Uses OpenCV's Haar Cascade (`haarcascade_frontalface_default.xml`) to detect faces in images.
- **Face Recognition**: Employs the LBPHFaceRecognizer to train on a reference face and verify faces in live webcam captures.
- **Webcam Integration**: JavaScript is injected to capture webcam frames in Google Colab, which are then processed in Python.
- **User Interface**: Provides an interactive button (`Capture & Verify`) to trigger face verification and display results with annotations.

## Configuration

The following parameters are defined in the code:

- `REFERENCE_PATH`: Path to the reference image (`PHOTO.JPG`).
- `FACE_SIZE`: Size to which detected faces are resized (`200x200` pixels).
- `THRESHOLD`: Confidence threshold for LBPH matching (lower = better match, default is 80).

## Usage

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```
2. Navigate to the project directory:

   ```bash
   cd <project-directory>
   ```
3. Upload the reference image (`PHOTO.JPG`) to the Google Colab environment.
4. Run the notebook or script in Google Colab:
   - Execute the cells in sequence to load the reference image, train the recognizer, and initialize the webcam.
   - Click the `Capture & Verify` button to capture a webcam frame and verify the face.
5. The system will:
   - Display the reference image.
   - Show the live webcam feed (via JavaScript).
   - Output the verification result (`MATCH` or `NOT MATCH`) with confidence score and an annotated image.

## Files

- `main.ipynb`: The main Jupyter notebook containing the code for face detection, recognition, and webcam integration.
- `PHOTO.JPG`: The reference image (not included; user must provide).
- `README.md`: This file, providing an overview and instructions for the project.

## Notes

- Ensure the reference image contains a clear, frontal face for accurate training.
- The webcam functionality requires browser permission for camera access.
- The LBPH threshold (`THRESHOLD`) can be adjusted to tune the sensitivity of face matching.
- This project is designed to run in Google Colab due to its JavaScript and webcam integration.

## Limitations

- The system is trained on a single reference face, so it only verifies against that face.
- Performance may vary based on lighting, face angle, or image quality.
- Webcam access may not work in some environments if camera permissions are denied.
