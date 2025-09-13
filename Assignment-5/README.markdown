# Text Detection and Extraction with Tesseract OCR

## Overview

This project implements a text detection and extraction system using Tesseract OCR and OpenCV in a Google Colab environment. The system processes an input image, detects text regions, draws bounding boxes around detected text, and extracts the text content with a confidence threshold.

## Requirements

To run this project, you need the following dependencies:

- Python 3.x
- OpenCV (`opencv-python`)
- Pytesseract (`pytesseract`)
- Tesseract OCR (`tesseract-ocr`)
- NumPy (`numpy`)
- Google Colab patches (`google-colab`)

You can install the dependencies using the following commands:

```bash
!apt-get install -y tesseract-ocr
!pip install pytesseract opencv-python numpy google-colab
```

## Setup

1. **Image Input**: An image file named `image.jpeg` is required for text detection. Upload it to the Google Colab environment (e.g., via the sidebar or `files.upload()`).
2. **Tesseract OCR**: The Tesseract OCR engine must be installed in the environment, as shown in the installation command above.

## Functionality

- **Image Preprocessing**: Converts the input image to grayscale, applies denoising, and performs binary thresholding using Otsu's method.
- **Text Detection**: Uses Tesseract OCR to identify text regions in the preprocessed image, returning bounding box coordinates and confidence scores.
- **Bounding Box Visualization**: Draws green rectangles around detected text regions with a confidence score greater than 60.
- **Text Extraction**: Extracts text from regions with a confidence score above 60 and joins them into a single string.
- **Visualization**: Displays the original image and the image with bounding boxes using `cv2_imshow` (Google Colab-specific).

## Usage

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```
2. Navigate to the project directory:

   ```bash
   cd <project-directory>
   ```
3. Upload the input image (`image.jpeg`) to the `/content/` directory in Google Colab.
4. Run the notebook or script in Google Colab:
   - Execute the cells to install dependencies, load the image, process it, detect text, and visualize results.
   - The script will:
     - Display the original image.
     - Display the image with detected text regions (bounding boxes).
     - Print the extracted text.
5. Ensure the image file path (`/content/image.jpeg`) is correct or modify it as needed.

## Files

- `main.ipynb`: The main Jupyter notebook containing the code for image processing, text detection, visualization, and extraction.
- `image.jpeg`: The input image for text detection (not included; user must provide).
- `README.md`: This file, providing an overview and instructions for the project.

## Notes

- The input image (`image.jpeg`) should contain clear, legible text for optimal detection.
- The confidence threshold for text detection is set to 60. Adjust this value in the `mark_text_regions` and `extract_text` functions to modify sensitivity.
- The project is designed for Google Colab due to the use of `cv2_imshow` and the Colab-specific file upload mechanism.
- Ensure Tesseract OCR is properly installed in the environment, as it is a dependency for `pytesseract`.

## Limitations

- Text detection accuracy depends on image quality, text clarity, and lighting conditions.
- The system may struggle with complex backgrounds, low-contrast text, or non-standard fonts.
- Only text with a confidence score above 60 is extracted and visualized, which may exclude some valid text regions.