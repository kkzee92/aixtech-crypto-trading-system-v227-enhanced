# AIxTech Crypto Trading System v227-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class, refined indicators (enhanced Stochastic RSI, improved VWAP deviation, Ichimoku Cloud proxy, multi-horizon confluence with adaptive regime weighting and volume-price), advanced anomaly detection, and strengthened zero-trust cyber/data security architecture. Research and educational purposes only. Builds on v223+ and modular patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over prior versions:

- Refined Stochastic RSI proxy with adaptive periods and better overbought/oversold confirmation
- Improved VWAP deviation proxy incorporating volume spikes and multi-horizon fair value
- Added simplified Ichimoku Cloud proxy (Tenkan/Kijun/Senkou spans) for trend and support/resistance confluence
- Enhanced multi-horizon trend confluence with adaptive weighting per regime/asset class + volume-price influence
- Improved anomaly detection incorporating new indicators (StochRSI extremes, VWAP deviations, Ichimoku cloud breaks)
- Strengthened zero-trust security: further expanded secret redaction (more AI-agent, RWA, restaking, modular DA, newer L2/L3, Grok/xAI, abstract/solana-svm, trading-bot, yield/perp, chain-specific keys), tighter volume entropy, continuity, gap, and spike checks; improved audit log integrity
- Synthetic data mode by default for CI and safe development
- Modular structure for extensibility, inspired by zeekiankok92 AI harness patterns

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
PYTHONPATH=src python -m crypto_trading demo --asset-class defi
PYTHONPATH=src python -m crypto_trading demo --asset-class perp
PYTHONPATH=src python -m crypto_trading demo --asset-class layer2
PYTHONPATH=src python -m crypto_trading demo --asset-class meme
PYTHONPATH=src python -m crypto_trading demo --asset-class high_vol
PYTHONPATH=src python -m crypto_trading demo --asset-class ai
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
