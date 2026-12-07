# Insider Selling Signal

Does **aggregate insider selling** tell us something about the S&P 500? This project studies the
distribution of daily net insider sales, turns extreme selling into a trading signal and compares
it with buy-and-hold, with macro context (GDP growth, unemployment) from FRED.

## How it works

```mermaid
flowchart LR
    I["Insider_data.csv<br/>daily insider buys/sells"] --> N["Net sales per day"]
    G["GSPC.csv<br/>S&P 500"] --> J["Join on date"]
    N --> J
    J --> D["Distribution of net sales<br/>histogram · tail area"]
    D --> T["Threshold x₀<br/>(e.g. net ≤ −16)"]
    T --> S["Signal days<br/>heavy insider selling"]
    S --> B["Backtest<br/>signal strategy vs buy-and-hold"]
    F["FRED<br/>GDP growth · unemployment"] --> C["Macro context"]
    B --> C
```

## Repository structure

```
.
├── Analysis.ipynb      # distribution, threshold, backtest vs buy-and-hold, FRED macro
├── Guarga1.ipynb       # exploratory analysis
├── Insider_data.csv    # aggregate insider transactions
└── GSPC.csv            # S&P 500 index
```

## Run

```bash
pip install pandas numpy matplotlib pandas-datareader
jupyter notebook Analysis.ipynb
```
Change `start_date` / `end_date` at the top of the notebook to study a different period
(e.g. 2004–2008 around the financial crisis).
