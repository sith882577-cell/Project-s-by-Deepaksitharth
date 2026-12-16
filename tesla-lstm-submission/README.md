# Tesla Stock Price Prediction using LSTM

This project predicts Tesla's **next-day closing price** using an LSTM neural network.
The model looks at the **previous 60 days** of data to predict the next day.

## Files

| File / Folder | What it is |
|---|---|
| `Copy_of_tesla.ipynb` | Main project: code + outputs + graphs |
| `tesla-stock-price.csv` | Dataset |
| `results/` | All graphs, metrics and the saved model |

## How to run

1. Install the libraries (the notebook also does this in its first cell):
   ```
   pip install tensorflow pandas numpy scikit-learn matplotlib seaborn
   ```
2. Keep `tesla-stock-price.csv` in the same folder as the notebook.
3. Open `Copy_of_tesla.ipynb` (Jupyter or Google Colab) and click **Run all**.

## Dataset

* Daily Tesla stock prices from **15 Oct 2015 to 15 Oct 2018** (756 days).
* Columns: date, open, high, low, close, volume.

## Data preprocessing

1. **Removed a bad row** – the first row had the time `11:34` instead of a date.
2. **Sorted the data** from oldest to newest (the file was newest first).
3. **Fixed volume** – removed commas like `4,787,699` and converted to numbers.
4. **Missing values** – none found.
5. **Feature selection** – kept columns related to the close price: `close, open, high, low, volume` and a 10-day moving average.
6. **Split** – 70% train, 15% validation, 15% test (in time order, no shuffling).
7. **Scaling** – values scaled to 0–1 using the training data only.

## Model

```
Input: last 60 days (6 features each)
  → LSTM (64 units) → Dropout
  → LSTM (32 units) → Dropout
  → Dense (16) → Dense (1)  = predicted close price
```
* Loss: MSE, Optimizer: Adam
* Early stopping on validation loss to avoid overfitting (training stopped at 47 epochs)

## Results

Measured on the test data (May 7 – Oct 15, 2018, 113 days). The "naive baseline" simply predicts that tomorrow's price = today's price.

| Metric | LSTM | Naive baseline |
|---|---|---|
| MAE | $17.86 | $8.34 |
| MSE | 501.90 | 150.62 |
| RMSE | $22.40 | $12.27 |
| MAPE | 5.83% | 2.70% |
| R² | 0.367 | 0.810 |

* Direction (up/down) predicted correctly: **44.2%**
* Predicted price for next day (16 Oct 2018): **$273.94**

**Summary:** The LSTM follows the general trend of the price, but it did **not beat** the simple baseline on this test period.

## Graphs

All graphs are in the `results/` folder.

| Graph | Shows |
|---|---|
| `predictions_full.png` | Actual vs predicted prices (full timeline) |
| `test_zoom.png` | Test period: actual vs LSTM vs baseline |
| `loss_curve.png` | Training and validation loss |
| `error_analysis.png` | Prediction errors |
| `correlation_heatmap.png` | How the features relate to each other |
| `price_history.png` | Tesla close price over time |
| `key_outputs_summary.png` | Summary table of the results |

![Predictions](results/predictions_full.png)
![Test zoom](results/test_zoom.png)

## Key observations

* The predicted line is **smoother and slower** than the real price. It reacts late to sudden jumps and drops (for example the spike in August 2018).
* Stock prices are very hard to predict. Using yesterday's price is already a strong guess, so the LSTM could not beat it.
* Direction accuracy is below 50%, so the model cannot reliably tell if the price will go up or down.
* Training and validation loss are close, so the model is **not overfitting**.

## Challenges faced

* The raw data was messy (wrong order, a bad row, commas in numbers).
* The dataset is small (about 750 days).
* The test period was much more volatile than the training period.

## Possible improvements

* Predict daily **price change (returns)** instead of the price itself.
* Add more data and indicators (RSI, MACD, market index, news sentiment).
* Tune the settings (window size, units, dropout) and try GRU or other models.
* Use walk-forward validation for a more reliable test.

*Educational project – not financial advice.*
