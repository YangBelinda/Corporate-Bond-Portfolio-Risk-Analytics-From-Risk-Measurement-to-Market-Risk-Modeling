# Market Risk Analytics Framework

## Corporate Bond Portfolio Risk Management Using Python

This project develops an end-to-end, decision-oriented market risk analytics framework for an investment-grade corporate bond portfolio using publicly available data and Python.

The iShares iBoxx $ Investment Grade Corporate Bond ETF (LQD) is used as a transparent portfolio case study. The objective is not to demonstrate isolated bond-pricing formulas, but to connect market data, portfolio exposures, risk measurement, stress testing, risk management, and executive reporting in one reproducible workflow.

**Portfolio snapshot:** 29 July 2026  
**Primary deliverable:** [Open the full market risk analysis notebook](Corporate_Bond_Portfolio_Market_Risk_Analytics.ipynb)
![Executive Risk Dashboard](assets/executive_risk_dashboard.png)

## Risk framework

```text
Market Data
    ↓
Portfolio Analysis
    ↓
Risk Measurement
    ↓
Stress Testing
    ↓
Risk Management
    ↓
Risk Reporting
```

## Business questions

The analysis is designed to answer the questions a market-risk team would raise:

- Where is interest-rate risk concentrated across sectors and maturities?
- Which key-rate tenor contributes the most yield-curve sensitivity?
- How large are losses under parallel-rate, non-parallel-curve, spread, and combined shocks?
- How do hypothetical losses compare with historical tail-risk benchmarks?
- Which risks should management prioritize, and what actions could be evaluated?

## Analytical coverage

- Portfolio composition, sector allocation, maturity profile, issuer concentration, and top holdings
- Treasury-curve construction and market-spread context
- Modified duration, DV01, convexity, and risk-contribution analysis
- Cash-flow-based key-rate duration using projected portfolio cash flows
- Historical VaR and Expected Shortfall as concise tail-risk benchmarks
- Parallel and non-parallel interest-rate stress testing
- Credit-spread and combined rate-and-spread stress testing
- Historical drawdown analysis and selected stress episodes
- Risk-priority assessment, management actions, and executive risk reporting

## Selected findings

| Risk dimension | Portfolio result | Management interpretation |
|---|---:|---|
| Fixed-income market value | USD 32.59bn | Reference exposure base for risk measurement and stress testing |
| Modified duration | 7.90 years | Materially long-duration portfolio profile |
| Portfolio DV01 | USD 25.75mn per bp | Material sensitivity to parallel interest-rate moves |
| DV01 at 10 years and beyond | 62.7% | Interest-rate risk is concentrated in longer maturities |
| Largest key-rate contributor | 20Y: 25.0% of summed KRD | The 20-year node is the largest individual curve-risk contributor |
| One-day 99% Expected Shortfall | 1.56% | Historical short-horizon tail-loss benchmark |
| Severe Joint Sell-Off | 14.30% loss; 9.15× 99% ES | Largest selected hypothetical stress and primary combined-risk scenario |
| Deepest selected historical drawdown | 2022 Rate Shock: 25.07% | Demonstrates vulnerability to persistent multi-period losses |

Results reflect the portfolio snapshot, market-data dates, scenario definitions, and modelling assumptions documented in the notebook. They should not be interpreted as forecasts.

## Repository structure

```text
corporate-bond-market-risk-analytics/
├── Corporate_Bond_Portfolio_Market_Risk_Analytics.ipynb
├── Data/
│   └── raw/
│       ├── LQD holdings and fund data
│       ├── projected portfolio cash flows
│       ├── FRED Treasury yield series
│       ├── ICE BofA corporate OAS proxy
│       └── Federal Reserve zero-curve parameters
├── DATA_SOURCES.md
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

## How to run

1. Clone or download this repository.
2. Create a Python environment and install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Confirm that the input files are stored under `Data/raw/`.
4. Open `Corporate_Bond_Portfolio_Market_Risk_Analytics.ipynb` in JupyterLab.
5. Restart the kernel and run all cells in sequence.

The notebook uses relative paths and does not require an API key.

## Data sources

- [iShares LQD fund page](https://www.ishares.com/us/products/239566/ishares-iboxx-investment-grade-corporate-bond-etf): holdings, fund analytics, and projected cash-flow snapshots
- [Federal Reserve Economic Data](https://fred.stlouisfed.org/): constant-maturity Treasury yields and the ICE BofA US Corporate Index Option-Adjusted Spread proxy
- [Federal Reserve nominal yield-curve data](https://www.federalreserve.gov/data/nominal-yield-curve.htm): zero-coupon yield-curve parameters

See [DATA_SOURCES.md](DATA_SOURCES.md) for the file-level data inventory, observation dates, and usage notes.

## Methodological boundaries

- LQD is used as a transparent public-data proxy for an investment-grade corporate bond portfolio; this is not an internal bank trading or banking-book position.
- Key-rate sensitivity is estimated from the published aggregate projected cash-flow schedule rather than security-level contractual cash flows.
- Callable-bond exercise, default migration, recovery, transaction costs, market impact, and dynamic portfolio rebalancing are not modelled.
- The corporate OAS series is used as a broad market proxy and does not represent issuer-level spread risk.
- Historical VaR and Expected Shortfall are benchmarks, not substitutes for the scenario and stress-testing framework.

## Development roadmap

Potential extensions include automated data updates, derivatives-based hedging, optionality and non-linear risk, liquidity risk, multi-asset aggregation, a Streamlit dashboard, and automated risk reporting.

## Disclaimer

This repository is an independent analytical project for educational and portfolio-demonstration purposes. It does not constitute investment advice, a regulatory risk report, or an official publication of iShares, BlackRock, the Federal Reserve, FRED, or ICE Data Indices. Third-party datasets remain subject to their respective source terms and are not relicensed under the repository's software license.
