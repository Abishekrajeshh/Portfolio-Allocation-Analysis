# Building and testing a stock portfolio

A class project on Modern Portfolio Theory. I picked stocks using 2017 to 2022 prices, then checked how the portfolio would have done in 2023.

## How it works

1. Take S&P 500 companies in three sectors: consumer discretionary, industrials and materials.
2. Keep the three stocks with the best return in each sector.
3. Find the best mix at 100 levels of risk, with at least 2% in every stock.
4. Pick one mix and run it through 2023 four ways.

## What I found

All four ways ended close together, from 23.13% with monthly rebalancing to 23.48% with buy and hold. Trading more didn't help.

One warning: picking past winners and testing one good year for the market isn't proof that this works.

The code is in `BDM_Project.ipynb`. It's a class exercise, not investment advice.
