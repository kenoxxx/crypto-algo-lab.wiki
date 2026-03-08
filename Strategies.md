# Strategies

This page explains how trading strategies are structured and used inside `crypto-algo-lab`.

## Overview

A strategy is a self-contained piece of logic that receives market data and decides when to open, manage, and close positions.  
The framework aims to keep strategies simple to write, while making them easy to plug into both backtests and live trading.

## Core ideas

- Separate data loading from strategy logic (strategies receive ready OHLCV data or precomputed features).
- Keep side effects (orders, logging, metrics) behind clear interfaces.
- Make it easy to reuse the same strategy code for different exchanges, symbols, and timeframes.

## Typical strategy structure

A minimal strategy usually contains:

- Initialization of parameters (symbol, timeframe, risk settings).
- Signal generation based on price, indicators, or other features.
- Position management (entry, stop loss, take profit, exit conditions).

A simplified example in pseudocode:

```python
class ExampleStrategy:
    def __init__(self, symbol: str, timeframe: str, risk_per_trade: float = 0.01):
        self.symbol = symbol
        self.timeframe = timeframe
        self.risk_per_trade = risk_per_trade

    def on_bar(self, bar, context):
        # bar: single OHLCV candle or row from a DataFrame
        # context: object giving access to positions, orders, etc.
        if self._should_open_long(bar, context):
            context.buy(self.symbol, risk=self.risk_per_trade)
        elif self._should_close_long(bar, context):
            context.close(self.symbol)

    def _should_open_long(self, bar, context) -> bool:
        ...

    def _should_close_long(self, bar, context) -> bool:
        ...
Actual implementations in the project follow the same principles but may use helper classes or base strategy classes.

Backtesting strategies
In backtests, the engine:

Loads OHLCV data using the shared data loader.

Iterates over candles and calls the strategy’s on_bar (or equivalent) method.

Simulates orders, fills, PnL, and account balance over time.

This makes it straightforward to swap strategies, symbols, or timeframes while keeping the same backtesting pipeline.

Parameters and configuration
Strategies are usually parameterized so you can:

Tune indicators (periods, thresholds, volatility filters).

Change risk settings (position size rules, max drawdown, leverage).

Run grid searches or optimization over parameter ranges.

Configuration can be passed directly in code, via config files, or via CLI arguments, depending on how you wire up the runner.

Examples
The repository includes example strategies under examples/ that demonstrate:

How to wire a strategy to the data loader.

How to run a quick backtest.

How to log results and inspect performance.

You can copy an example, rename the class, and gradually replace the entry/exit logic with your own rules.