# Cryptocurrency Price Volatility

Week 2 project, GNCIPL AI-ML Internship
Abhignyan Sonowal (102828) · Domain: Finance · Data: CoinGecko API, Alternative.me Fear & Greed Index

One year of daily prices for Bitcoin, Ethereum, Solana and Dogecoin, used to look at rolling averages, volatility, correlation and the link with market sentiment, plus a simple machine learning model.

## Files

- [Crypto_Price_Volatility.ipynb](Crypto_Price_Volatility.ipynb): the notebook, with outputs
- [Crypto_Price_Volatility_Presentation.pdf](Crypto_Price_Volatility_Presentation.pdf): the presentation (11 slides)
- [Crypto_Price_Volatility_Presentation.pptx](Crypto_Price_Volatility_Presentation.pptx): the same presentation as an editable PowerPoint file, with speaker notes
- [crypto_data.csv](crypto_data.csv): copy of the downloaded data, used if the live download fails
- [charts/](charts): charts from the notebook

## Results

Data from 28 December 2025 to 27 December 2026.

| Coin | Change over the year | Daily volatility |
|---|---|---|
| Bitcoin (BTC) | −43.9% | 2.60% |
| Ethereum (ETH) | −46.5% | 3.25% |
| Solana (SOL) | −51.9% | 3.35% |
| Dogecoin (DOGE) | −60.7% | 3.52% |

- **Correlation:** daily returns of every pair are between 0.80 and 0.90, so the coins move together.
- **Sentiment:** changes in the Fear & Greed Index move with Bitcoin's return on the same day (0.48) but not on the next day (0.06). The index uses volatility and momentum in its own formula, so part of the same-day link is built in.
- **Machine learning:** a logistic regression predicts if Bitcoin's next daily move will be bigger than usual. On the newest 67 days it was right 43 times (balanced accuracy 64%, no skill = 50%). On the days used to choose the model it scored only 52%, so the evidence is weak.

### Price of each coin (first day = 100)
![Price trend](charts/nb_trend.png)

### Bitcoin with 7-day and 30-day rolling averages
![Rolling averages](charts/nb_rolling.png)

### Volatility
![Volatility](charts/nb_volatility.png)

![30-day rolling volatility](charts/nb_rolling_vol.png)

### Correlation
![Correlation](charts/nb_correlation.png)

### Sentiment
![Fear and Greed Index and volatility](charts/nb_sentiment.png)

![Mood change against Bitcoin return](charts/nb_mood_vs_return.png)

### Machine learning: will the next move be big?
![Balanced accuracy of the model](charts/nb_model.png)

## How to run

Open the notebook in Google Colab and choose Runtime → Run all. No API key is needed. It downloads the most recent year, so the numbers will differ from the ones above. If the download fails, upload `crypto_data.csv` next to the notebook and run it again.
