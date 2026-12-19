# Trading Strategies - v209 Enhanced

## Overview
Multi-factor adaptive strategies tailored per asset class. Combines trend, momentum, volatility, volume, and regime information into a scored signal (buy/sell/hold).

## Key Indicators (implemented)
- RSI, MACD histogram, Bollinger %B, Stochastic, ATR, ADX, MFI proxy, OBV proxy, Heikin-Ashi direction proxy
- Stochastic RSI, Ultimate Oscillator, Supertrend proxy, Hull MA, TEMA (from prior)
- Ichimoku cloud proxy, Parabolic SAR proxy, TSI proxy
- Keltner Channel proxy, Williams %R, Commodity Channel Index (CCI) proxy
- CMF proxy, Force Index proxy, ROC proxy, Volume Profile POC proxy
- Aroon oscillator proxy, Vortex indicator proxy, Ease of Movement (EOM) proxy
- CMO proxy, RVI proxy, A/D line proxy (from v208)
- **New in v209:** VWAP proxy, Chaikin Oscillator proxy, Know Sure Thing (KST) proxy
- Multi-horizon trend (5/10/20/50/100/200) with SMA/EMA + adaptive weighting per regime/asset class + volume influence
- Regime classification (trending / volatile_trending / high_vol / ranging)
- Anomaly detection with z-score, mass, extremes across indicators including new ones

## Asset-Class Specific Weighting
Refined weights emphasizing:
- Higher trend + Supertrend/Donchian/HA/POC/Aroon/Vortex/RVI/VWAP/KST for major/perp/layer
- Higher momentum + Stochastic / Williams / MFI / Force / ROC / EOM / CMO / A/D / Chaikin for high_vol/meme
- Higher mean-reversion + volume/CMF/A/D for stable
- Elevated volume factor across classes

## Scoring & Signals
Composite tanh-normalized score with adaptive thresholds and anomaly dampening (now including VWAP/Chaikin/KST extremes).

All signals informational only. Paper-trading focused. No execution.
