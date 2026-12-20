# Market Microstructure Simulator

**Skills:** Python (NumPy, pandas, Plotly) · Streamlit · agent-based modeling · limit order books

**Keywords:** Market microstructure · Order book · Trading · Simulation · Liquidity

**[Live app](https://market-microstructure-simulator-unffozunxgihsalzxtmgau.streamlit.app)**

I built a limit order book from scratch to see how prices actually form. Market makers, noise traders and informed traders send orders into a price-time priority matching engine, and the app shows what happens to spreads, depth, slippage and price impact as you change the mix.

**What you can change:** the number of time steps, how wide market makers quote, how active noise traders are, and how often informed traders show up.

**What I found**
- **With balanced flow and no informed traders,** slippage clusters around zero and the spread settles at one tick
- **Depth builds away from the best bid and ask,** and market makers keep the price anchored
- **Informed traders are what move the price for good.** Noise trading creates temporary moves that market makers absorb

**What the app shows:** mid-price and spread paths, the slippage distribution, price impact by step, a trade blotter, a depth histogram and a Level II book snapshot.

**Run it:**
```bash
pip install -r requirements.txt
streamlit run app.py
```

**Notes:** `simulator/` holds the order book, agents and matching engine. Model design and formulas: [METHODOLOGY.md](METHODOLOGY.md).

## Pipeline

```mermaid
flowchart LR
    S0["Agents<br/>makers, noise, informed"]
    S1["Order flow"]
    S2["Matching engine<br/>price-time priority"]
    S3["Order book state"]
    S4["Metrics and<br/>Streamlit app"]
    S0 --> S1 --> S2 --> S3 --> S4
```
