# Intraday Trade-Level Market Microstructure Analysis Using Hawkes Processes

## Overview
This project analyzes short-horizon market microstructure dynamics using historical trade-level data from a highly liquid futures market. The goal is to understand trade clustering, endogenous order flow behavior, and short-term price impact using statistical modeling techniques commonly applied in quantitative research.

The analysis is research-focused and does not aim to produce a deployable trading strategy.

---

## Data
- Historical trade-level data from a liquid futures market
- Single trading day (intraday analysis)
- Each trade contains:
  - Timestamp (millisecond resolution)
  - Trade price
  - Trade quantity
  - Aggressor side (buy or sell)

Trades are sorted chronologically and treated as a continuous-time event sequence.

---

## Methodology

### Trade Arrival Modeling
Trade arrivals are modeled using a Hawkes point process with an exponential kernel. This allows us to quantify how past trades increase the likelihood of future trades, capturing clustering and self-exciting behavior in order flow.

Key quantities estimated:
- Baseline trade intensity (exogenous activity)
- Self-excitation strength
- Decay rate of excitation
- Branching ratio (fraction of trades generated endogenously)

Model parameters are estimated using maximum likelihood estimation.

---

### Order Flow Imbalance and Price Impact
To connect order flow to prices:
- Trades are classified as buyer- or seller-initiated
- A rolling order flow imbalance is computed
- Short-horizon future returns are calculated
- The correlation between imbalance and subsequent returns is measured

This analysis evaluates the strength and persistence of short-term price impact.

---

## Results

### Trade Clustering
- Strong clustering of trades is observed
- Estimated branching ratio is approximately 0.95
- Around 95% of trades are endogenously generated
- The process remains stable but highly reflexive

---

### Price Impact
- Order flow imbalance shows a small positive correlation (~0.04) with next returns
- Indicates transient price impact at very short time scales
- Consistent with high market efficiency in liquid futures markets

---

## Limitations
- Analysis is based on a single trading day
- Results may vary across days and market regimes
- Transaction costs, latency, and queue position are not modeled

---

## Disclaimer
This project is for educational and research purposes only and does not constitute trading advice.
