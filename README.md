# Stock Price Prediction Using LSTM

## Project Overview

This project uses a Long Short-Term Memory (LSTM) neural network to predict future stock prices based on historical stock market data. The model is trained on stock closing prices obtained from Yahoo Finance and learns patterns from previous price movements to forecast future values.

## Features

* Download real-time historical stock data using Yahoo Finance
* Data preprocessing and normalization
* LSTM-based deep learning model
* Stock price prediction
* Actual vs Predicted price visualization
* Model evaluation using MAE and RMSE
* Next-day stock price forecasting

## Technologies Used

* Python
* Jupyter Notebook
* TensorFlow / Keras
* NumPy
* Pandas
* Matplotlib
* Scikit-Learn
* Yahoo Finance (yfinance)

## Dataset

Historical stock price data is downloaded directly from Yahoo Finance using the `yfinance` library.

Example stock ticker:

* AAPL (Apple)
* MSFT (Microsoft)
* TSLA (Tesla)
* GOOGL (Google)
* NVDA (NVIDIA)

## Project Structure

```
Stock-Price-Prediction-LSTM/
│
├── Stock_Price_Prediction.ipynb
├── README.md
├── requirements.txt
└── screenshots/
    ├── stock_graph.png
    └── prediction_result.png
```

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/Stock-Price-Prediction-LSTM.git
cd Stock-Price-Prediction-LSTM
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install tensorflow pandas numpy matplotlib scikit-learn yfinance
```

## Running the Project

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run:

```bash
Stock_Price_Prediction.ipynb
```

## Model Architecture

The model consists of:

* 3 LSTM Layers
* Dropout Layers
* Dense Output Layer

Architecture:

```text
Input Layer
     ↓
LSTM (50 Units)
     ↓
Dropout (0.2)
     ↓
LSTM (50 Units)
     ↓
Dropout (0.2)
     ↓
LSTM (50 Units)
     ↓
Dropout (0.2)
     ↓
Dense (1)
```

## Results

The model predicts stock closing prices and compares them with actual values.

Evaluation Metrics:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)

## Example Output

```text
Predicted Next Day Price: 215.48
```

## Future Improvements

* Multi-stock prediction
* Sentiment analysis integration
* GRU and Transformer models
* Real-time prediction dashboard
* Hyperparameter tuning

## Author

Arshad Khan

## License

This project is developed for educational and learning purposes.
