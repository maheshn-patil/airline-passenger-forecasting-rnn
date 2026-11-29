# airline-passenger-forecasting-rnn
Time-series forecasting of airline passenger traffic using SimpleRNN and LSTM, with baseline comparison, sequence-length experiments and error analysis.
# ✈️ Airline Passenger Traffic Forecasting using RNN

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

## 📌 Project Overview

This project focuses on forecasting monthly airline passenger traffic using Recurrent Neural Networks (RNN) and Long Short-Term Memory (LSTM) networks.

The project uses historical airline passenger data to analyze temporal patterns, seasonal fluctuations, and long-term trends. It compares recurrent neural network architectures with a simple persistence baseline and investigates the impact of different input sequence lengths on forecasting performance.

## 🎯 Objectives

- Understand and analyze sequential time-series data.
- Implement SimpleRNN and LSTM architectures.
- Prevent data leakage through chronological splitting.
- Compare recurrent models with a persistence baseline.
- Analyze the impact of different sequence lengths.
- Evaluate forecasting performance using MAE and RMSE.
- Identify prediction errors and model limitations.

## 📊 Dataset

- **Dataset:** AirPassengers
- **Total observations:** 144
- **Time period:** January 1949 – December 1960
- **Frequency:** Monthly
- **Target variable:** Airline passenger count
- **Problem type:** Time-series forecasting
- **Unit:** Thousands of passengers

[View Dataset](https://raw.githubusercontent.com/jbrownlee/Datasets/master/airline-passengers.csv)

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow
- Keras
- Google Colab

## ⚙️ Project Workflow

1. Dataset loading and exploration
2. Time-series visualization
3. Chronological train-validation-test splitting
4. MinMax normalization
5. Sliding-window sequence generation
6. SimpleRNN and LSTM model development
7. Model training and optimization
8. Persistence baseline implementation
9. Model evaluation
10. Sequence-length experiments
11. Detailed prediction error analysis

## 🧠 Model Architectures

### SimpleRNN

- SimpleRNN layer with 32 units
- Tanh activation function
- Dropout rate of 0.2
- Dense output layer with one neuron

### LSTM

- LSTM layer with 32 units
- Tanh activation function
- Dropout rate of 0.2
- Dense output layer with one neuron

### Persistence Baseline

Predicts the next month's passenger count using the most recent observed passenger count.

## 🔧 Training Configuration

| Parameter | Configuration |
|---|---|
| Optimizer | Adam |
| Learning rate | 0.001 |
| Loss function | Mean Squared Error |
| Maximum epochs | 150 |
| Batch size | 8 |
| Dropout | 0.2 |
| Gradient clipping norm | 1.0 |
| Early stopping patience | 15 |
| Learning-rate reduction factor | 0.5 |
| Learning-rate reduction patience | 8 |
| Minimum learning rate | 0.0001 |

## 📈 Model Performance

### Initial Model Comparison (12-Month Window)

| Model | MAE | RMSE |
|---|---:|---:|
| Persistence Baseline | **46.36** | **53.72** |
| SimpleRNN | 48.19 | 55.19 |
| LSTM | 61.92 | 82.11 |

The persistence baseline achieved the lowest prediction errors in the initial 12-month comparison.

### Sequence-Length Experiments

| Model | Window Size | MAE | RMSE |
|---|---|---:|---:|
| SimpleRNN | 3 months | **41.12** | **48.31** |
| LSTM | 3 months | 60.42 | 68.91 |
| SimpleRNN | 6 months | 43.90 | 51.26 |
| LSTM | 6 months | 58.25 | 67.64 |
| SimpleRNN | 12 months | 51.94 | 59.47 |
| LSTM | 12 months | 60.09 | 82.08 |

All evaluation metrics are expressed in thousands of passengers. Lower values indicate better performance.

### Best Recorded Experiment

The SimpleRNN model with a 3-month input window achieved the lowest recorded errors among the sequence-length experiments:

- **MAE:** 41.12
- **RMSE:** 48.31
- **MAE improvement over persistence baseline:** Approximately 11.3%

A separate fixed-seed SimpleRNN experiment using a 3-month window produced an MAE of 50.90 and RMSE of 57.72, highlighting variability between neural network training runs.

## 🔍 Key Findings

- Airline passenger traffic exhibits seasonal patterns and long-term growth.
- SimpleRNN performed better than LSTM in the recorded experiments.
- Longer input sequences did not necessarily improve forecasting accuracy.
- The persistence baseline remained competitive with recurrent models.
- Predicting sudden seasonal passenger traffic peaks was challenging.
- Model performance varied between training runs.

## 📉 Limitations

- Limited dataset size of 144 observations.
- No external features such as holidays or economic indicators.
- Evaluation focuses on one-step-ahead forecasting.
- Experiments were not repeated across multiple random seeds.
- Gradient magnitudes were not directly measured.
- Sequence-length comparisons reused the same test set.

## 🚀 Future Improvements

- Implement GRU architectures.
- Compare with ARIMA, SARIMA and seasonal persistence models.
- Perform additional hyperparameter tuning.
- Use larger and more recent datasets.
- Implement multi-step forecasting.
- Evaluate models across multiple random seeds.

## 📂 Repository Structure

    airline-passenger-forecasting-rnn/
    ├── Airline_Passenger_Forecasting_RNN.ipynb
    ├── README.md
    └── Project_Report.pdf

| File | Description |
|---|---|
| [Airline_Passenger_Forecasting_RNN.ipynb](Airline_Passenger_Forecasting_RNN.ipynb) | Complete implementation, training, evaluation and visualizations |
| README.md | Project overview and documentation |
| [Project_Report.pdf](Project_Report.pdf) | Detailed academic project report |

## ▶️ How to Run the Project

1. Download the Jupyter notebook from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook**.
4. Upload `Airline_Passenger_Forecasting_RNN.ipynb`.
5. Select **Runtime → Run all**.
6. Explore the model predictions, evaluation metrics and visualizations.

The dataset is loaded directly from its online source within the notebook.

## 📝 Conclusion

This project demonstrates the application of recurrent neural networks to time-series forecasting.

The experimental results highlight the importance of data preprocessing, baseline comparison, sequence-length selection, model reproducibility and critical performance evaluation.

Although the 3-month SimpleRNN achieved the best individual experimental result, further experiments are required to establish consistent improvement over the persistence baseline.

## 👨‍💻 Author

**Maheshagouda N Patil**

**Batch:** October AI

---

⭐ If you find this project useful, consider starring the repository.
