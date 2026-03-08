# crypto-algo-lab

Open-source framework for researching, backtesting, and running algorithmic crypto trading strategies.

## Key Features

- OHLCV data loading via `ccxt` with support for multiple exchanges.
- Simple, extensible interface for backtesting trading strategies.
- Project structure suitable for turning research code into production bots.

## Quick Start

1. Install dependencies:
   ```bash
   pip install -e .
Run tests:

bash
pytest
Run an example strategy:

bash
python examples/basic_strategy.py
Data & Exchanges
Unified OHLCV loader built on top of ccxt.

Easy configuration of exchange, symbol, timeframe, and date range.

Designed to be reusable in both research notebooks and live trading code.

Strategies
Clear separation between data loading, strategy logic, and execution.

Support for iterative development: start in research mode, then move to live.

Example strategies included as starting points.

CI & Tests
GitHub Actions workflow to run tests on each push and pull request.

Basic smoke tests to ensure data loaders and strategies run end-to-end.

Room to extend with your own checks and deployment steps.

Useful Wiki Pages
[[Data loader]] – how to load OHLCV via ccxt.

[[Strategies]] – how to implement and test strategies.

[[CI & Tests]] – how the GitHub Actions setup works.