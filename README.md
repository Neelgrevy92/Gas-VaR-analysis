# Gas-VaR-analysis
How much can a $100k natural gas position lose in one day? Historical VaR, Expected Shortfall and Stressed VaR on Henry Hub prices, in Python.
# Gas Market Risk

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Neelgrevy92/Gas-VaR-analysis/blob/main/gas_var_analysis.ipynb)

How much could a trader holding **$100,000 of natural gas** lose in one day?

This project measures one-day market risk on Henry Hub spot prices with historical VaR, Expected Shortfall (ES) and Stressed VaR.

## Key result

| 99%, one day | Current (last 250 days) | Stressed (Feb 2020 - Feb 2021) | Difference |
| --- | ---: | ---: | ---: |
| VaR | $30,623 | $31,185 | +2% |
| Expected Shortfall | $38,551 | $47,490 | **+23%** |

The two periods have almost the same VaR, but not the same risk. VaR only shows where the worst losses start; Expected Shortfall shows how severe they are.

*Figures as of December 15, 2026.*

![Henry Hub prices and daily returns](figures/prices_and_returns.png)

## Method

1. **Data checks:** duplicates, missing values, gaps. Data before 2008 is excluded because many trading days are missing.
2. **VaR and ES:** historical method on the last 250 daily returns, checked on a small example computed by hand.
3. **Stressed VaR:** the 250-day window with the highest 99% VaR since 2008.

## Run it

Click **Open In Colab** above, then *Runtime > Run all*. The data loads by itself.

To run it locally:

```bash
pip install -r requirements.txt
jupyter notebook gas_var_analysis.ipynb
```

## Limits

- Spot prices usually move more sharply than the futures traders mostly use.
- At 99%, a 250-day window relies on only 2 or 3 observations.
- One-day horizon, long and linear position only (no options).

## Next steps

- Backtest the rolling VaR
- Full revaluation of a gas options portfolio, using my [Black-Scholes pricer](https://github.com/Neelgrevy92/black-scholes-engine-v1)
- LNG cargo from the US to Europe: margin at risk during the voyage, with and without a TTF hedge
- Link between temperature shocks (heating degree days) and gas price volatility

## Data

Henry Hub natural gas spot price, US Energy Information Administration, via [FRED (DHHNGSP)](https://fred.stlouisfed.org/series/DHHNGSP). CSV from [eco3min](https://eco3min.fr/en/natural-gas-price-history-dataset/).
