# AIxTech Crypto Trading System v209-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class, refined indicators (VWAP proxy, Chaikin Oscillator proxy, Know Sure Thing (KST) proxy, refined multi-horizon adaptive weighting), advanced anomaly detection, and strengthened zero-trust cyber/data security architecture. Research and educational purposes only. Builds on v208 and prior + modular patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over v208:

- Added VWAP proxy for volume-weighted average price relative positioning
- Added Chaikin Oscillator proxy for accumulation/distribution momentum
- Added Know Sure Thing (KST) proxy for multi-period rate-of-change momentum
- Refined multi-horizon trend confluence with further adaptive weighting and volume influence
- Improved anomaly detection incorporating new indicators (VWAP extremes, Chaikin divergences, KST extremes)
- Strengthened zero-trust security: expanded secret redaction (additional L2/modular/AI-agent patterns), tighter volume spike and continuity checks in OHLC validation, refined AuditLog key rotation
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
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
