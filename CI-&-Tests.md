# CI & Tests

This page describes how continuous integration (CI) and tests are set up for `crypto-algo-lab`.

## Overview

The project uses GitHub Actions to run tests automatically on pushes and pull requests.[page:4]  
The goal is to catch breaking changes early, especially around data loading and strategy execution.

## GitHub Actions workflow

A typical workflow file (for example, `.github/workflows/tests.yml`) does the following:[page:4]  

- Checks out the repository.
- Sets up a Python environment.
- Installs the project and test dependencies.
- Runs the test suite with `pytest`.

This ensures that all commits go through the same basic verification before being merged.

## Tests structure

Tests usually cover three main areas:

- Data loading: verifying that the OHLCV loader returns correctly shaped data for supported exchanges and symbols.
- Strategies: checking that example strategies run end-to-end on small datasets without errors.
- Utilities and helpers: any additional components used by the framework (indicators, position sizing, etc.).

Where possible, tests avoid hard dependencies on external services by mocking exchange responses or using small, static fixtures.

## Dealing with external APIs

Some tests may call real exchange APIs via `ccxt`, which can fail due to network issues, rate limits, or legal restrictions (for example HTTP 451 responses).[page:1]  
In CI, it is recommended to:

- Prefer mocked tests for core logic.
- Limit live API calls to a small set of smoke tests.
- Gracefully skip tests when certain HTTP errors occur, treating them as environment issues rather than code bugs.

## Adding new tests

When you add or change functionality, consider adding tests that:

- Cover the new behavior with minimal external dependencies.
- Run quickly enough to fit into the regular CI workflow.
- Provide clear failure messages when assumptions are broken.

This keeps the framework reliable as new strategies, exchanges, or features are introduced.

## Next steps

- See [[Data loader]] for details on how exchange data is fetched and how to test it.
- See [[Strategies]] to understand how strategy logic is structured and how to test it.