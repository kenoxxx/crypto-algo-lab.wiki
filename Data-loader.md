# Data loader

This page explains how to load OHLCV data using the `ccxt`-based data loader in `crypto-algo-lab`.

## Overview

The framework provides a thin wrapper around `ccxt` to fetch OHLCV candles from supported exchanges in a consistent way.[page:1][page:3]  
You configure the exchange, symbol, timeframe, and time range once, and the loader returns a clean pandas DataFrame ready for research or backtesting.[page:1][page:3]  

## Basic usage

A typical call to the loader looks like this:

```python
from crypto_algo_lab.data.loader import fetch_ohlcv

df = fetch_ohlcv(
    exchange_id="binance",
    symbol="BTC/USDT",
    timeframe="1h",
    start="2024-01-01",
    end="2024-02-01",
)
exchange_id is any exchange supported by ccxt and enabled in the project.

symbol follows the BASE/QUOTE convention (for example, ETH/USDT).

timeframe is a standard ccxt timeframe like 1m, 5m, 1h, 4h, 1d.

start and end define the time range and can be strings or datetimes.

The function returns a DataFrame indexed by timestamp with columns like open, high, low, close, and volume.[page:1]

Exchange configuration
Exchanges are created internally using ccxt with sane defaults for public data access.[page:1]
If you need API keys (for example, for private endpoints in live trading), you can extend the factory that creates the exchange instance or pass credentials via environment variables.[page:1]

Examples of supported exchange_id values:

binance

bybit

okx

(Actual support depends on which exchanges are wired up in the project code.)[page:1]

Handling errors and limitations
Because the loader talks to real exchange REST APIs, requests can fail due to rate limits, network issues, or legal restrictions.[page:1]
For example, some regions may receive HTTP 451 for certain endpoints, which should be treated as an environment or connectivity issue rather than a bug in the loader itself.[page:1]

In tests and CI you can:

Mock fetch_ohlcv or exchange.load_markets() to avoid hitting real APIs.

Use exchanges that are reliably reachable from your CI environment.

Skip or mark tests when specific HTTP errors (such as 451) occur