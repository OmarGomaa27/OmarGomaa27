# Omar Gomaa

MS in Artificial Intelligence @ Northeastern University, Boston, MA

I build and evaluate ML systems end to end, from data collection through modeling, evaluation, and deployment. Currently focused on time-series forecasting, reinforcement learning, and applied research methodology (significance testing, ablations, walk-forward validation).

omargomaa27@gmail.com

---

## Selected Work

### Gold Volatility Forecasting
[github.com/khgaurav/macro-commodity-ml](https://github.com/khgaurav/macro-commodity-ml)

3-person team project. Led the LSTM and Lasso modeling tracks and built the cross-model evaluation layer for a gold volatility forecasting system using 29 commodity, FX, and macro features across 4,300+ daily observations.

- QLIKE 0.305 at h=5 vs. 0.393 for the HAR industry benchmark, significant at p=0.0009 (Diebold-Mariano test, Newey-West correction)
- Designed the feature-ablation study identifying implied volatility (GVZ) as the dominant predictor
- Backtested volatility-targeted position sizing: Sharpe 0.43 to 1.26 over a 237-day walk-forward window

### survival-game
[github.com/OmarGomaa27/survival-game](https://github.com/OmarGomaa27/survival-game)

Reinforcement learning environment and tabular Q-learning agent, with an explicit research question, a proper train/eval protocol, and a learning-rate sweep experiment. Results reported against pre-stated targets, including the one it missed.

### mosaic-generator
[Live demo](https://huggingface.co/spaces/omargomaa27/mosaic-generator)

Image-to-mosaic generator with a modular, type-hinted Python package, tile-resize and hash-keyed chart caching, and a benchmarked 63x speedup at grid size 16.

---
