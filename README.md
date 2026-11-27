# Neural SDE Market Scenario Generation

Experimental quantitative modeling project for learning how stochastic differential equations and neural networks can generate financial return scenarios beyond a simple geometric Brownian motion baseline.

![Project overview](assets/project-overview.png)

## Scope

- Explore stylized facts in IDX equities and crypto assets.
- Build GBM and Heston baselines.
- Prepare ETH/USDT hourly return windows.
- Train and calibrate a Neural SDE with PyTorch and `torchsde`.
- Evaluate generated paths using distributional and time-series diagnostics.
- Apply simulated paths to historical portfolio-risk analysis.

## Data

- Phase 1: selected IDX equities plus SOL-USD and XRP-USD.
- Phases 3-6: ETH/USDT 1-hour OHLCV from Binance.

Market data is downloaded inside the notebooks and is not redistributed in this repository.

## Project pipeline

| Phase | Notebook | Focus |
|---|---|---|
| 1 | [Foundations](NeuralSDE_Fase1_Colab.ipynb) | GBM, Euler-Maruyama, and stylized facts |
| 2 | [Neural SDE foundations](NeuralSDE_Fase2_Colab.ipynb) | `torchsde` and synthetic Heston paths |
| 3 | [Data pipeline](NeuralSDE_Fase3_Colab%20%281%29.ipynb) | ETH/USDT hourly windows and diagnostics |
| 4 | [Baselines](NeuralSDE_Fase4_Colab.ipynb) | GBM and Heston calibration |
| 5 | [Training](NeuralSDE_Fase5_Colab.ipynb) | Neural SDE training and comparison |
| 6 | [Evaluation](NeuralSDE_Fase6_Colab.ipynb) | Calibration, scorecard, and portfolio risk |

Run the notebooks sequentially in Google Colab. Each notebook contains its own dependency setup and explanatory notes.

## Selected results

![Generated versus real data](phase6_final_results.png)

![Portfolio-risk simulation](phase6_portfolio_risk.png)

The final experiment did **not** outperform the Heston benchmark on every evaluation metric. This is retained intentionally: the repository documents the full modeling process, including model limitations, calibration behavior, and validation results.

## Tools

Python, PyTorch, `torchsde`, NumPy, pandas, SciPy, Matplotlib, Seaborn, `ccxt`, and `yfinance`.

## Disclaimer

Educational research only. This repository is not investment advice and should not be used as a production risk model.
