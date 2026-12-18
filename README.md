# Market Microstructure Simulator

**[Live app](https://market-microstructure-simulator-unffozunxgihsalzxtmgau.streamlit.app)**

An agent-based limit order book. Market makers, noise traders and informed traders interact through a price-time priority matching engine, and you can watch how spreads, depth, slippage and price impact respond.

## What You Can Change

- **Simulation length:** number of time steps
- **Market maker quote width:** in ticks
- **Noise trader intensity**
- **Informed trader arrival probability**

## What It Shows

- Mid-price and spread paths
- Slippage distribution and price impact by step
- Trade blotter, depth histogram and a Level II book snapshot

## Takeaways

- **With balanced flow and no informed traders,** slippage clusters around zero and spreads settle at the minimum tick
- **Depth builds away from the inside quote,** and market makers anchor the price
- **Informed traders** are what create lasting price impact

## Run It

```bash
pip install -r requirements.txt
streamlit run app.py
```

`simulator/` holds the order book, agents and matching engine; `app.py` is the dashboard.

Model design, execution formulas and extensions: [METHODOLOGY.md](METHODOLOGY.md)
