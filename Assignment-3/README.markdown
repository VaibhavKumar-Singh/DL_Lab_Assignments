# CIFAR-10 Image Classification with CNN

## Overview

This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify images from the CIFAR-10 dataset, which contains 60,000 32x32 color images across 10 classes. The model incorporates data augmentation, batch normalization, and dropout to improve performance. The project also includes functionality to upload and classify custom images.

## Requirements

To run this project, you need the following dependencies:

- Python 3.x
- TensorFlow (`tensorflow`)
- NumPy (`numpy`)
- Matplotlib (`matplotlib`)
- Scikit-learn (`scikit-learn`)
- Google Colab (`google-colab`) (for image upload functionality)

You can install the dependencies using pip:

```bash
pip install tensorflow numpy matplotlib scikit-learn google-colab
```

## Dataset

The CIFAR-10 dataset, provided by TensorFlow/Keras (`tensorflow.keras.datasets.cifar10`), contains:

- **Training set**: 50,000 images
- **Test set**: 10,000 images
- **Classes**: 10 (airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck)
- **Image size**: 32x32 pixels (RGB)

## Preprocessing

- **Normalization**: Pixel values are scaled to the range [0, 1] by dividing by 255.
- **Label Encoding**: Labels are converted to one-hot encoded format using `to_categorical`.
- **Data Augmentation**: Applied to training data using `ImageDataGenerator` with:
  - Rotation (up to 15 degrees)
  - Width/height shift (up to 10%)
  - Horizontal flip

## Model Architecture

The CNN is built using a Sequential model in Keras with the following layers:

1. **Conv Block 1**:
   - Conv2D (32 filters, 3x3, ReLU, same padding)
   - BatchNormalization
   - Conv2D (32 filters, 3x3, ReLU, same padding)
   - BatchNormalization
   - MaxPooling2D (2x2)
   - Dropout (0.25)
2. **Conv Block 2**:
   - Conv2D (64 filters, 3x3, ReLU, same padding)
   - BatchNormalization
   - Conv2D (64 filters, 3x3, ReLU, same padding)
   - BatchNormalization
   - MaxPooling2D (2x2)
   - Dropout (0.25)
3. **Conv Block 3**:
   - Conv2D (128 filters, 3x3, ReLU, same padding)
   - BatchNormalization
   - MaxPooling2D (2x2)
   - Dropout (0.25)
4. **Fully Connected Layers**:
   - Flatten
   - Dense (128 units, ReLU)
   - BatchNormalization
   - Dropout (0.5)
   - Dense (10 units, softmax)

## Training

The model is trained with the following configuration:

- **Optimizer**: Adam
- **Loss Function**: Categorical Crossentropy
- **Metrics**: Accuracy
- **Epochs**: 10
- **Batch Size**: 64
- **Validation Data**: Test set used for validation during training
- **Data Augmentation**: Applied via `ImageDataGenerator` during training

## Evaluation

- The model is evaluated on the test set to compute accuracy and loss.
- Precision and recall are calculated using `precision_score` and `recall_score` (macro-averaged).
- Custom image classification is supported by uploading images in Google Colab, with predictions visualized using Matplotlib.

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
   - Execute the cells to load the dataset, preprocess, train the model, and evaluate performance.
   - Upload a custom image (JPEG/PNG) in Colab to classify it using the trained model.
   - The script will:
     - Train the CNN and display test accuracy, precision, and recall.
     - Show the uploaded image with its predicted class label.

## Files

- `main.ipynb`: The main Jupyter notebook containing the code for data preprocessing, model training, evaluation, and custom image classification.
- `README.md`: This file, providing an overview and instructions for the project.

## Notes

- The CIFAR-10 dataset is automatically loaded via `tensorflow.keras.datasets.cifar10`, so no external dataset file is required.
- The model uses data augmentation, batch normalization, and dropout to improve generalization and prevent overfitting.
- Custom image uploads require the image to be resized to 32x32 pixels and normalized before prediction.
- The project is designed for Google Colab due to the use of `google-colab` for file uploads and visualization.

## Limitations

- The model is trained for 10 epochs to balance training time and performance. More epochs or hyperparameter tuning may improve accuracy.
- CIFAR-10 images are low-resolution (32x32), which may limit accuracy for complex objects.
- Custom image classification assumes the input image matches the CIFAR-10 classes; performance may degrade for out-of-distribution images.