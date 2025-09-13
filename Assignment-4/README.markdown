# Weather Temperature Prediction with LSTM

## Overview

This project implements a Long Short-Term Memory (LSTM) neural network using TensorFlow and Keras to predict future temperatures based on historical weather data. The model uses a time-series approach, forecasting temperatures for the next 20 days based on the `Temp3pm` feature from a weather dataset.

## Requirements

To run this project, you need the following dependencies:

- Python 3.x
- Pandas (`pandas`)
- NumPy (`numpy`)
- Scikit-learn (`scikit-learn`)
- TensorFlow (`tensorflow`)
- Matplotlib (`matplotlib`)

You can install the dependencies using pip:

```bash
pip install pandas numpy scikit-learn tensorflow matplotlib
```

## Dataset

The dataset used is a weather dataset (e.g., `weather.csv`), which contains historical weather data. The project focuses on the `Temp3pm` column (temperature at 3 PM) for prediction. Ensure the dataset is placed in the project directory as `weather.csv`.

## Preprocessing

- **Feature Selection**: The `Temp3pm` column is selected as the primary feature for prediction.
- **Missing Values**: Handled using forward fill (`ffill`).
- **Normalization**: Data is scaled to the range \[0, 1\] using `MinMaxScaler`.
- **Sequence Creation**: The data is transformed into sequences of 10 time steps (`sequence_length`) to predict the next time step (`prediction_horizon=1`).
- **Train-Test Split**: The dataset is split into 80% training and 20% testing data.

## Model Architecture

The neural network is built using a Sequential model in Keras with the following layers:

1. **LSTM (50 units)**: First LSTM layer with `return_sequences=True` to output sequences.
2. **Dropout (0.2)**: Dropout layer to prevent overfitting.
3. **LSTM (50 units)**: Second LSTM layer.
4. **Dropout (0.2)**: Another dropout layer.
5. **Dense (1 unit)**: Output layer for predicting the next temperature.

## Training

The model is trained with the following configuration:

- **Optimizer**: Adam
- **Loss Function**: Mean Squared Error
- **Epochs**: 10
- **Batch Size**: 32
- **Validation Split**: 20% of the training data is used for validation.

## Prediction

- The model predicts temperatures for the next 20 days by iteratively using the last 10 time steps to forecast the next temperature.
- Predictions are inverse-transformed to the original temperature scale using the `MinMaxScaler`.

## Evaluation

- The model is evaluated on the test set using mean squared error (MSE) loss.
- A plot compares actual vs. predicted temperatures for the test data.

## Usage

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```
2. Navigate to the project directory:

   ```bash
   cd <project-directory>
   ```
3. Place the `weather.csv` dataset in the project directory.
4. Run the Python script (e.g., `main.py`):

   ```bash
   python main.py
   ```

   This will:
   - Load and preprocess the dataset.
   - Train the LSTM model.
   - Evaluate the model on the test set.
   - Generate and display predictions for the next 20 days.
   - Plot actual vs. predicted temperatures.

## Files

- `main.py`: The main script containing the code for data preprocessing, model training, prediction, and visualization.
- `weather.csv`: The input weather dataset (not included; user must provide).
- `README.md`: This file, providing an overview and instructions for the project.

## Notes

- The dataset (`weather.csv`) must include a `Temp3pm` column for temperature data.
- The model assumes a univariate time series (single feature: `Temp3pm`). For multivariate forecasting, modify the feature selection and preprocessing steps.
- The sequence length (`sequence_length=10`) and prediction horizon (`prediction_horizon=1`) can be adjusted to experiment with different time windows.
- The project includes a mechanism to select the best model based on performance, but the provided code assumes the initial LSTM model as the default.

## Limitations

- The model is trained on a single feature (`Temp3pm`). Including additional features (e.g., humidity, pressure) may improve accuracy.
- Long-term predictions (20 days) may accumulate errors due to the iterative forecasting approach.
- The dataset must be clean and consistent to avoid preprocessing errors.