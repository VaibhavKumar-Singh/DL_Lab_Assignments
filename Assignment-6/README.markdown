# Sentiment Analysis with LSTM on IMDb Dataset

## Overview

This project implements a Long Short-Term Memory (LSTM) neural network using TensorFlow and Keras to perform sentiment analysis on the IMDb movie review dataset. The model classifies reviews as positive or negative based on their text content.

## Requirements

To run this project, you need the following dependencies:

- Python 3.x
- TensorFlow (`tensorflow`)
- NumPy (`numpy`)
- Matplotlib (`matplotlib`)

You can install the dependencies using pip:

```bash
pip install tensorflow numpy matplotlib
```

## Dataset

The project uses the IMDb dataset provided by TensorFlow/Keras (`tensorflow.keras.datasets.imdb`), which contains:

- **Training set**: 25,000 movie reviews
- **Test set**: 25,000 movie reviews
- **Vocabulary**: Limited to the top 10,000 most frequent words
- **Labels**: Binary (0 for negative, 1 for positive sentiment)

## Preprocessing

- The dataset is pre-tokenized, with words converted to integer indices.
- Sequences are padded or truncated to a fixed length of 200 tokens using `pad_sequences`.

## Model Architecture

The neural network is built using a Sequential model in Keras with the following layers:

1. **Embedding**: Maps 10,000-word vocabulary to 128-dimensional vectors, with input length of 200 tokens.
2. **LSTM**: 128 units with dropout (0.2) and recurrent dropout (0.2) to prevent overfitting.
3. **Dense**: Single output unit with sigmoid activation for binary classification.

## Training

The model is trained with the following configuration:

- **Optimizer**: Adam
- **Loss Function**: Binary Crossentropy
- **Metrics**: Accuracy
- **Epochs**: 3
- **Batch Size**: 64
- **Validation Split**: 20% of the training data is used for validation.

## Evaluation

- The model is evaluated on the test set to compute loss and accuracy.
- Predictions are converted to binary outputs (threshold &gt; 0.5) to calculate the number of correct and incorrect predictions.
- Training and validation accuracy/loss are visualized using Matplotlib.

## Usage

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```
2. Navigate to the project directory:

   ```bash
   cd <project-directory>
   ```
3. Run the Python script (e.g., `main.py`):

   ```bash
   python main.py
   ```

   This will:
   - Load and preprocess the IMDb dataset.
   - Train the LSTM model.
   - Evaluate the model on the test set.
   - Print the test accuracy and the number of correct/wrong predictions.
   - Display plots for training/validation accuracy and loss.

## Files

- `main.py`: The main script containing the code for data preprocessing, model training, evaluation, and visualization.
- `README.md`: This file, providing an overview and instructions for the project.

## Notes

- The IMDb dataset is automatically loaded via `tensorflow.keras.datasets.imdb`, so no external dataset file is required.
- The model uses a fixed sequence length of 200 tokens. Adjusting `max_len` may impact performance.
- The number of epochs (3) is set for quick training. Increasing epochs may improve accuracy but risks overfitting.
- Dropout layers are included to reduce overfitting, but further hyperparameter tuning (e.g., LSTM units, dropout rate) could enhance performance.

## Limitations

- The model is trained on the top 10,000 words, which may exclude rare words that carry sentiment.
- Longer training times or more complex architectures (e.g., bidirectional LSTM) could improve accuracy but increase computational cost.
- The binary classification assumes clear positive/negative sentiment, which may not capture nuanced reviews.