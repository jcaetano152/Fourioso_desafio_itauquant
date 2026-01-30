# 📈 Fourioso: A Fourier-Based Trading Strategy

Fourioso is a quantitative trading tool that leverages **Fourier Analysis** to predict stock price movements. It operates on the principle that complex financial time-series data can be decomposed into a sum of simpler, periodic sine waves. By identifying these underlying cycles, the strategy extrapolates them to forecast future price points and generate trading signals.



## 🧠 The Core Concept

Any complex signal $S(t)$, such as a stock's historical price, can be approximated as a combination of simple sine waves, each defined by its amplitude ($A$), frequency ($\omega$), phase ($\phi$), and offset ($c$):

$$S(t) \approx c_0 + \sum_{n=1}^{N} A_n \sin(\omega_n t + \phi_n)$$

The model identifies the best-fitting set of these waves for recent price data and sums them to project the next day's price.

## ⚙️ How It Works

The strategy utilizes a **walk-forward methodology** to simulate real-world trading:

1.  **Data Windowing**: The model uses a fixed rolling window (e.g., the last 100 days) of price history for training.
2.  **Signal Decomposition**: The algorithm iteratively identifies the most dominant sine waves within the window. It finds the best-fitting wave, subtracts it from the signal, and repeats the process for the residual until the desired number of waves is reached.
3.  **Extrapolation**: The identified waves are extended one step into the future.
4.  **Signal Generation**:
    * **BUY (1)**: Predicted Price > Current Closing Price.
    * **SELL (-1)**: Predicted Price < Current Closing Price.
    * **HOLD (0)**: Predicted Price = Current Price.
5.  **Backtesting**: The strategy calculates historical performance by tracking a cumulative equity curve starting from a capital base of 1.0.

## 🚀 Getting Started

### Prerequisites

Ensure you have the following Python libraries installed:

```bash
pip install numpy pandas scipy yfinance plotly scikit-learn
