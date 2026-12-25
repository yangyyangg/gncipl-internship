# Stock Price Movement of Tech Giants

Week 1 project, GNCIPL AI-ML Internship
Abhignyan Sonowal (102828) · Domain: Finance · Data: Yahoo Finance

One year of daily stock data for Apple, Google, Microsoft and Amazon, used to look at price trend, trading volume, moving averages and volatility.

## Files

- [Stock_Price_Movement_Simple.ipynb](Stock_Price_Movement_Simple.ipynb): the notebook
- [Stock_Price_Movement_Presentation.pdf](Stock_Price_Movement_Presentation.pdf): the presentation (9 slides)
- [charts/](charts): charts from the notebook

## Results

Data from 22 December 2025 to 22 December 2026.

| Stock | Change over the year | Daily volatility |
|---|---|---|
| Apple (AAPL) | +27.1% | 1.60% |
| Amazon (AMZN) | +18.6% | 2.21% |
| Microsoft (MSFT) | −4.2% | 2.22% |
| Google (GOOGL) | −6.9% | 2.20% |

Apple had the biggest gain and the lowest volatility. The other three were almost equally volatile.

### Closing price
![Closing price](charts/nb_close.png)

### Daily volume
![Daily volume](charts/nb_volume.png)

### Apple with 20-day and 50-day moving averages
![Moving averages](charts/nb_ma.png)

### Volatility
![Volatility](charts/nb_volatility.png)

## How to run

Open the notebook in Google Colab and choose Runtime → Run all. It needs internet access to download the data. It always fetches the most recent year, so the numbers will differ from the ones above.
