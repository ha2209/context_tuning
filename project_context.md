# GitHub Copilot Project Instructions
## Quantitative Finance Team - Bank of America

These instructions define how Copilot should generate and modify code for quantitative finance projects in this repository.

---

## Project Context

- **Language**: Python 3.11+
- **Paradigm**: Highly object-oriented
  - Favor classes, composition, encapsulation, and clear interfaces
  - Avoid script-style or procedural code except for minimal entrypoints
  - Design for extensibility and reusability across multiple research projects
- **Package Management**: uv (fast, Rust-based package installer and resolver)
- **Testing Framework**: pytest (with powerful fixtures, parametrization, and plugins)
- **Packaging**: Installable with `uv pip install .` using pyproject.toml with src/ layout
- **Repository Host**: GitHub Enterprise (internal) or GitHub (for open-source derivatives)
- **Data Handling**: Pandas, NumPy, and Polars for high-performance operations
- **Financial Domain**: Time-series analysis, risk modeling, portfolio optimization, derivatives pricing, and backtesting

---

## Mandatory Folder Layout

All new files and code must respect this structure:

```
├── .python-version     # Python version for uv (e.g., "3.11")
├── .venv/              # Virtual environment (ignored by Git, managed by uv)
├── config/             # Configuration files (e.g., config.json, risk_params.yaml)
├── inputs/             # Input data files - market data, reference data (ignored by Git)
├── outputs/            # Output data/results - reports, charts, positions (ignored by Git)
├── logs/               # Application logs - audit trails, error logs (ignored by Git)
├── notebooks/          # Jupyter notebooks for research and exploratory analysis
├── scripts/            # Standalone scripts for data pipelines, batch processing
├── src/                # Main package source code (Python package)
│   └── <package_name>/ # Your package (e.g., quant_toolkit)
│       ├── __init__.py
│       ├── core/           # Core business logic (models, analytics, calculations)
│       ├── data/           # Data access layer (loaders, transformers, validators)
│       ├── models/         # Financial models (pricing, risk, forecasting)
│       ├── analytics/      # Analytics and metrics computation
│       ├── utils/          # Utility functions and helpers (including logging configuration)
│       └── exceptions.py   # Custom exception definitions
├── tests/              # Unit and integration tests (mirrors src/ structure)
│   ├── conftest.py     # Shared pytest fixtures
│   ├── unit/
│   ├── integration/
│   └── fixtures/       # Test data and mock objects
├── docs/               # Sphinx or MkDocs documentation
├── .gitignore
├── README.md
├── pyproject.toml      # Project metadata, dependencies, and tool configuration
├── uv.lock             # Lockfile for reproducible installs (managed by uv, commit to Git)
└── .pre-commit-config.yaml  # Git hooks for code quality
```

### Rules:
- Place all library/application code under `src/<package_name>/` in a proper Python package
- Place all tests under `tests/`, mirroring the `src/` package structure
- Treat `.venv/`, `inputs/`, `outputs/`, and `logs/` as generated/ignored content
- **Commit `uv.lock`** to version control for reproducible builds across environments
- **Commit `.python-version`** to ensure consistent Python version across the team
- Use `logs/` for all application logging output (required for audit and compliance)
- Use `notebooks/` for exploratory data analysis and research documentation
- Use `scripts/` for production pipelines and batch jobs
- Keep sensitive data, credentials, and proprietary algorithms out of version control

---

## Development Standards

Copilot must follow these standards when creating or editing code:

### Object-Oriented Design
- Prefer composition over inheritance by default
- Encapsulate state with private or protected attributes (use underscore prefix)
- Expose a small, explicit public interface on each class (API principle)
- Apply SOLID principles, especially Single Responsibility and Dependency Inversion
- Avoid global state and free functions unless they are:
  - Small, pure mathematical helpers
  - Entrypoints (e.g., `main()` function in scripts)
- **Financial Domain Pattern**: Use strategy pattern for different pricing models, factory pattern for instrument creation

### Type Hints
- Use full Python type hints on:
  - All function and method parameters
  - All return types
  - Important attributes and class-level fields
- Leverage `typing` module for complex types: `Union`, `Optional`, `TypedDict`, `Protocol`
- For numerical code, use specific types:
  - `np.ndarray` for arrays
  - `pd.DataFrame` and `pd.Series` for DataFrames
  - `Decimal` for precise financial calculations (avoid float for monetary values)
- Use `NewType` for domain-specific types (e.g., `Price`, `Quantity`, `Rate`)

### Documentation
- Add **Google-style docstrings** for:
  - All public modules
  - All public classes
  - All public methods and functions
- Docstrings must include:
  - Brief description of purpose
  - Args: Parameter types and meanings
  - Returns: Return type and meaning
  - Raises: Exceptions that may be raised
  - Examples: Usage examples for complex functions
  - Notes: Mathematical formulas, assumptions, or business logic context
- **Financial Context**: Always document:
  - Market conventions (day count, business day rules)
  - Data assumptions (frequency, timezone, currency)
  - Model limitations and boundary conditions
  - References to academic papers or industry standards (e.g., Black-Scholes, VaR methodologies)

### Error Handling
- Use exceptions for error conditions
- Do not use magic return codes or `None` for error signaling when an exception is appropriate
- Define custom exceptions in `src/<pkg>/exceptions.py`:
  - `DataValidationError`: For invalid market/reference data
  - `CalculationError`: For numerical instability or convergence failures
  - `ConfigurationError`: For misconfigured parameters
  - `MarketDataError`: For missing or stale market data
- Always validate inputs at API boundaries (public methods)
- Log errors and warnings appropriately for production monitoring
- For numerical computations, handle edge cases (division by zero, negative square roots, etc.)

### Testing

**Use pytest as the standard testing framework for all projects.**

#### Core Testing Requirements
- Every non-trivial class or function must have corresponding pytest test cases in `tests/`
- Use pytest's fixture system for test data and setup/teardown
- Use descriptive test function names: `test_<function>_<scenario>_<expected_result>`
- **Test Coverage Requirements**:
  - Unit tests: >80% code coverage
  - Integration tests for data pipelines and end-to-end workflows
  - Regression tests for financial calculations (compare against known results)
  - Use `pytest-cov` for coverage reporting

#### Financial Testing Best Practices
- **Fixtures**: Use pytest fixtures for market data, instruments, and test portfolios
- **Parametrization**: Test multiple scenarios with `@pytest.mark.parametrize`
- **Boundary Conditions**: Test edge cases (zero prices, extreme volatility, edge dates)
- **Regression Testing**: Validate against known closed-form solutions
- **Property-Based Testing**: Use `hypothesis` for invariants (e.g., put-call parity)
- **Mocking**: Mock external data sources and APIs in unit tests with `pytest-mock`
- **Test Organization**: Use markers to separate test types
  - `@pytest.mark.unit` - Fast unit tests
  - `@pytest.mark.integration` - Integration tests
  - `@pytest.mark.slow` - Long-running tests (Monte Carlo, backtests)
  - `@pytest.mark.regression` - Regression tests against known values

#### Pytest Configuration

**File: `pyproject.toml`** (add to existing configuration):
```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
markers = [
    "unit: Fast unit tests",
    "integration: Integration tests",
    "slow: Slow tests (Monte Carlo, backtests)",
    "regression: Regression tests against known values",
]
addopts = [
    "-v",                          # Verbose output
    "--strict-markers",            # Error on unknown markers
    "--cov=src",                   # Coverage for src/ directory
    "--cov-report=html",           # HTML coverage report
    "--cov-report=term-missing",   # Show missing lines in terminal
    "--tb=short",                  # Shorter traceback format
]
# Optionally ignore slow tests by default
# addopts = ["-m", "not slow"]
```

#### Test Commands

```bash
# Run all tests
pytest

# Run only unit tests (fast)
pytest -m unit

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test file
pytest tests/unit/test_pricing.py

# Run specific test function
pytest tests/unit/test_pricing.py::test_black_scholes_call_option

# Run tests matching pattern
pytest -k "option"

# Run with verbose output and show print statements
pytest -v -s

# Run only fast tests (exclude slow)
pytest -m "not slow"

# Run in parallel (requires pytest-xdist)
pytest -n auto
```

#### Example: Basic Pytest Test

**File: `tests/unit/test_pricing.py`**
```python
import pytest
import numpy as np
from decimal import Decimal
from src.models.pricing import BlackScholesModel, OptionType


class TestBlackScholesModel:
    """Tests for Black-Scholes option pricing model."""
    
    def test_call_option_pricing_basic(self):
        """Test call option pricing with standard parameters."""
        model = BlackScholesModel()
        price = model.price(
            spot=100.0,
            strike=100.0,
            time_to_maturity=1.0,
            risk_free_rate=0.05,
            volatility=0.2,
            option_type=OptionType.CALL,
        )
        
        # Expected value calculated independently
        assert price == pytest.approx(10.45, rel=0.01)
    
    def test_put_call_parity(self):
        """Test that put-call parity holds."""
        model = BlackScholesModel()
        S, K, T, r, sigma = 100.0, 100.0, 1.0, 0.05, 0.2
        
        call_price = model.price(S, K, T, r, sigma, OptionType.CALL)
        put_price = model.price(S, K, T, r, sigma, OptionType.PUT)
        
        # Put-Call Parity: C - P = S - K*exp(-rT)
        parity_diff = call_price - put_price
        expected_diff = S - K * np.exp(-r * T)
        
        assert parity_diff == pytest.approx(expected_diff, abs=0.01)
    
    def test_option_price_increases_with_volatility(self):
        """Test that option price increases with volatility."""
        model = BlackScholesModel()
        params = dict(spot=100, strike=100, time_to_maturity=1, risk_free_rate=0.05)
        
        price_low_vol = model.price(**params, volatility=0.1, option_type=OptionType.CALL)
        price_high_vol = model.price(**params, volatility=0.3, option_type=OptionType.CALL)
        
        assert price_high_vol > price_low_vol
    
    def test_option_price_at_zero_volatility_raises_error(self):
        """Test that zero volatility raises appropriate error."""
        model = BlackScholesModel()
        
        with pytest.raises(ValueError, match="Volatility must be positive"):
            model.price(
                spot=100, strike=100, time_to_maturity=1,
                risk_free_rate=0.05, volatility=0.0, option_type=OptionType.CALL
            )


@pytest.mark.regression
class TestBlackScholesRegression:
    """Regression tests against known benchmark values."""
    
    # Known test cases from academic literature
    BENCHMARK_CASES = [
        # (S, K, T, r, sigma, option_type, expected_price)
        (100, 100, 1.0, 0.05, 0.2, OptionType.CALL, 10.4506),
        (100, 110, 1.0, 0.05, 0.2, OptionType.CALL, 5.7897),
        (100, 90, 1.0, 0.05, 0.2, OptionType.PUT, 2.8264),
    ]
    
    @pytest.mark.parametrize(
        "spot,strike,maturity,rate,vol,opt_type,expected",
        BENCHMARK_CASES,
        ids=["ATM_call", "OTM_call", "OTM_put"]
    )
    def test_against_benchmark_values(
        self, spot, strike, maturity, rate, vol, opt_type, expected
    ):
        """Test pricing against known benchmark values."""
        model = BlackScholesModel()
        price = model.price(spot, strike, maturity, rate, vol, opt_type)
        assert price == pytest.approx(expected, rel=0.001)
```

#### Example: Pytest Fixtures for Financial Data

**File: `tests/conftest.py`** (shared fixtures across all tests)
```python
import pytest
import pandas as pd
import numpy as np
from datetime import datetime, timedelta
from pathlib import Path


@pytest.fixture
def sample_market_data():
    """Fixture providing sample market data for testing."""
    dates = pd.date_range(start="2025-01-01", end="2025-12-31", freq="D")
    np.random.seed(42)
    
    return pd.DataFrame({
        "date": dates,
        "open": 100 + np.random.randn(len(dates)).cumsum(),
        "high": 102 + np.random.randn(len(dates)).cumsum(),
        "low": 98 + np.random.randn(len(dates)).cumsum(),
        "close": 100 + np.random.randn(len(dates)).cumsum(),
        "volume": np.random.randint(1_000_000, 10_000_000, len(dates)),
    })


@pytest.fixture
def sample_portfolio():
    """Fixture providing a sample portfolio for testing."""
    return {
        "AAPL": {"shares": 100, "cost_basis": 150.00},
        "GOOGL": {"shares": 50, "cost_basis": 2800.00},
        "MSFT": {"shares": 75, "cost_basis": 320.00},
    }


@pytest.fixture
def mock_data_dir(tmp_path):
    """Fixture providing temporary directory for test data."""
    data_dir = tmp_path / "test_data"
    data_dir.mkdir()
    return data_dir


@pytest.fixture
def option_params():
    """Fixture providing standard option parameters."""
    return {
        "spot": 100.0,
        "strike": 100.0,
        "time_to_maturity": 1.0,
        "risk_free_rate": 0.05,
        "volatility": 0.2,
    }


@pytest.fixture(scope="session")
def test_config():
    """Session-scoped fixture for test configuration."""
    return {
        "tolerance": 1e-6,
        "random_seed": 42,
        "simulation_paths": 10000,
    }
```

#### Example: Parametrized Tests

```python
import pytest
from src.analytics.risk import calculate_var


class TestVaRCalculation:
    """Tests for Value at Risk calculation."""
    
    @pytest.mark.parametrize(
        "returns,confidence_level,expected_var",
        [
            ([-0.02, -0.01, 0.00, 0.01, 0.02], 0.95, -0.019),
            ([-0.05, -0.03, -0.01, 0.01, 0.03], 0.95, -0.047),
            ([-0.02, -0.01, 0.00, 0.01, 0.02], 0.99, -0.0198),
        ],
        ids=["low_vol", "high_vol", "99pct_confidence"]
    )
    def test_var_calculation(
        self, returns, confidence_level, expected_var
    ):
        """Test VaR calculation with different scenarios."""
        var = calculate_var(returns, confidence_level)
        assert var == pytest.approx(expected_var, abs=0.001)
```

#### Example: Testing with Mocks

```python
import pytest
from unittest.mock import Mock, patch, call
from src.data.market_data_loader import MarketDataLoader


class TestMarketDataLoader:
    """Tests for market data loader."""
    
    @patch("src.data.market_data_loader.requests.get")
    def test_fetch_data_from_api(self, mock_get):
        """Test fetching data from external API."""
        # Setup mock response
        mock_response = Mock()
        mock_response.status_code = 200
        mock_response.json.return_value = {
            "symbol": "AAPL",
            "price": 150.00,
        }
        mock_get.return_value = mock_response
        
        # Test
        loader = MarketDataLoader()
        data = loader.fetch_price("AAPL")
        
        # Assertions
        assert data["symbol"] == "AAPL"
        assert data["price"] == 150.00
        mock_get.assert_called_once()
    
    def test_load_from_file(self, mock_data_dir, sample_market_data):
        """Test loading data from file."""
        # Write test data
        data_file = mock_data_dir / "AAPL.csv"
        sample_market_data.to_csv(data_file, index=False)
        
        # Load and verify
        loader = MarketDataLoader(data_dir=mock_data_dir)
        loaded_data = loader.load_prices("AAPL")
        
        assert len(loaded_data) == len(sample_market_data)
        assert "close" in loaded_data.columns
```

#### Example: Property-Based Testing with Hypothesis

```python
import pytest
from hypothesis import given, strategies as st
import numpy as np
from src.models.pricing import BlackScholesModel, OptionType


class TestBlackScholesProperties:
    """Property-based tests for Black-Scholes model."""
    
    @given(
        spot=st.floats(min_value=50, max_value=200),
        strike=st.floats(min_value=50, max_value=200),
        volatility=st.floats(min_value=0.1, max_value=1.0),
    )
    def test_call_price_always_positive(
        self, spot, strike, volatility
    ):
        """Property: Call option price should always be non-negative."""
        model = BlackScholesModel()
        price = model.price(
            spot=spot,
            strike=strike,
            time_to_maturity=1.0,
            risk_free_rate=0.05,
            volatility=volatility,
            option_type=OptionType.CALL,
        )
        assert price >= 0
    
    @given(
        spot=st.floats(min_value=80, max_value=120),
        strike=st.floats(min_value=80, max_value=120),
    )
    def test_put_call_parity_property(self, spot, strike):
        """Property: Put-call parity should always hold."""
        model = BlackScholesModel()
        T, r, sigma = 1.0, 0.05, 0.2
        
        call = model.price(spot, strike, T, r, sigma, OptionType.CALL)
        put = model.price(spot, strike, T, r, sigma, OptionType.PUT)
        
        parity_lhs = call - put
        parity_rhs = spot - strike * np.exp(-r * T)
        
        assert parity_lhs == pytest.approx(parity_rhs, abs=0.01)
```

#### Example: Integration Tests

```python
import pytest
import pandas as pd
from src.pipelines.backtest_pipeline import BacktestPipeline


@pytest.mark.integration
class TestBacktestPipeline:
    """Integration tests for backtesting pipeline."""
    
    def test_full_backtest_pipeline(
        self, sample_market_data, tmp_path
    ):
        """Test complete backtest pipeline from data load to results."""
        # Setup
        output_dir = tmp_path / "backtest_results"
        pipeline = BacktestPipeline(
            strategy="mean_reversion",
            start_date="2025-01-01",
            end_date="2025-12-31",
        )
        
        # Execute
        results = pipeline.run(data=sample_market_data)
        pipeline.save_results(output_dir)
        
        # Verify
        assert results["total_return"] is not None
        assert results["sharpe_ratio"] is not None
        assert (output_dir / "backtest_report.html").exists()
        assert (output_dir / "trades.csv").exists()


@pytest.mark.slow
class TestMonteCarloSimulation:
    """Slow tests for Monte Carlo simulations."""
    
    def test_monte_carlo_convergence(self, test_config):
        """Test that Monte Carlo simulation converges to expected value."""
        from src.models.monte_carlo import MonteCarloSimulation
        
        sim = MonteCarloSimulation(
            n_paths=test_config["simulation_paths"],
            random_seed=test_config["random_seed"],
        )
        
        result = sim.price_european_option(
            spot=100, strike=100, maturity=1.0,
            rate=0.05, volatility=0.2
        )
        
        # Should converge to Black-Scholes price
        expected = 10.45  # Known Black-Scholes value
        assert result == pytest.approx(expected, rel=0.05)
```

#### Testing Best Practices Summary

1. **Organization**: Use markers to organize tests by type and speed
2. **Fixtures**: Create reusable fixtures in `conftest.py`
3. **Parametrization**: Test multiple scenarios efficiently
4. **Mocking**: Isolate units by mocking external dependencies
5. **Coverage**: Maintain >80% coverage, check with `pytest --cov`
6. **Regression**: Keep tests for known values to prevent regressions
7. **Property Testing**: Use hypothesis for mathematical invariants
8. **Naming**: Use descriptive test names that document behavior
9. **Fast Tests**: Keep unit tests fast (<100ms each)
10. **CI/CD**: Run tests automatically on every commit

#### Required Pytest Plugins

Add to `requirements-dev.txt`:
```
pytest>=7.4.0
pytest-cov>=4.1.0          # Coverage reporting
pytest-mock>=3.11.0        # Enhanced mocking
pytest-xdist>=3.3.0        # Parallel test execution
pytest-timeout>=2.1.0      # Timeout for slow tests
pytest-benchmark>=4.0.0    # Performance benchmarking
hypothesis>=6.82.0         # Property-based testing
```

### Code Quality & Performance
- **Linting & Formatting**:
  - Use `black` for code formatting (line length: 100)
  - Use `isort` for import sorting
  - Use `mypy` for static type checking
  - Use `ruff` or `flake8` for linting
  - Configure pre-commit hooks for automatic checks
- **Performance Considerations**:
  - Vectorize operations with NumPy/Pandas instead of Python loops
  - Use `numba` JIT compilation for performance-critical numerical code
  - Profile code with `cProfile` or `line_profiler` before optimizing
  - Cache expensive computations (use `functools.lru_cache` or custom caching)
  - For large datasets, consider `dask` or `polars` for out-of-core processing
- **Data Handling**:
  - Always specify data types explicitly when creating DataFrames
  - Use categorical types for columns with limited cardinality
  - Avoid chain indexing; use `.loc` and `.iloc` properly
  - Handle missing data explicitly (don't ignore NaNs silently)
  - Validate data integrity with assertions or schema validation libraries (e.g., `pandera`)

### Financial Domain Standards
- **Precision**: Use `Decimal` for monetary amounts; use appropriate rounding
- **Dates & Times**: 
  - Use `datetime` with timezone awareness for timestamps
  - Use business day calendars (e.g., `pandas.tseries.offsets` or `pandas_market_calendars`)
  - Document day count conventions (ACT/360, 30/360, etc.)
- **Market Data**:
  - Always document data sources and update frequencies
  - Implement staleness checks for real-time or intraday data
  - Version reference data (curve definitions, instrument parameters)
- **Calculations**:
  - Document model assumptions and limitations
  - Provide references for formulas (textbooks, papers, or industry standards)
  - Include numerical stability checks
  - Separate market risk factors from model parameters
- **Reproducibility**:
  - Set random seeds for Monte Carlo simulations
  - Version control model parameters and configurations
  - Log all data transformations and calculation steps

### Logging Standards

**ALL code must implement comprehensive logging for audit, compliance, and debugging purposes.**

#### Core Requirements
- Use Python's built-in `logging` module (never use `print()` statements in production code)
- All logs must be written to the `logs/` directory
- The `logs/` directory must be ignored by Git (add to `.gitignore`)
- Logs must include high-precision timestamps (ISO 8601 format with timezone)
- Implement structured logging with consistent formatting for automated parsing
- Use appropriate log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL

#### Log File Organization
Logs must be organized by purpose and automatically rotated:
```
logs/
├── application.log          # General application logs
├── audit.log                # Audit trail for compliance (calculations, data access)
├── error.log                # Error and exception logs only
├── performance.log          # Performance metrics and profiling
└── archive/                 # Rotated log files
    ├── application.log.2026-01-01
    ├── audit.log.2026-01-01
    └── ...
```

#### Logging Configuration Standards
- **Log Format**: Include timestamp (with milliseconds), log level, module name, function name, line number, and message
- **Timestamp Format**: ISO 8601 with timezone: `YYYY-MM-DDTHH:MM:SS.fff+00:00`
- **Encoding**: UTF-8
- **File Rotation**: 
  - Rotate daily at midnight (UTC)
  - Keep minimum 90 days for compliance (configurable per regulatory requirements)
  - Maximum file size: 100MB before rotation
  - Compress rotated files (gzip)
- **Log Levels by Environment**:
  - Development: DEBUG
  - Staging: INFO
  - Production: WARNING (with INFO for audit logs)

#### What to Log

**REQUIRED Logging (for audit and compliance)**:
- **All financial calculations**:
  - Input parameters (market data, model parameters)
  - Calculation start/end timestamps
  - Intermediate results (if relevant for audit)
  - Final results
  - Any assumptions or approximations used
- **Data access and modifications**:
  - Source of data (file path, database, API endpoint)
  - Data load timestamps
  - Data validation results
  - Any data transformations applied
- **User actions** (if multi-user system):
  - User ID and action performed
  - Timestamp of action
  - Resources accessed or modified
- **System state changes**:
  - Configuration changes
  - Model parameter updates
  - Reference data updates
- **Errors and exceptions**:
  - Full stack traces
  - Context (what operation was being performed)
  - Input data that caused the error (if safe to log)
  - Recovery actions taken

**RECOMMENDED Logging**:
- Performance metrics (execution time for expensive operations)
- Cache hits/misses
- External API calls (request/response metadata, not sensitive data)
- Warnings about data quality issues or anomalies

**NEVER Log**:
- Personally Identifiable Information (PII)
- Credentials, API keys, or secrets
- Full credit card numbers or account numbers
- Encryption keys or tokens
- Proprietary trading algorithms (log only metadata/identifiers)

#### Structured Logging Fields

For audit and compliance, include these fields in structured log entries:
```python
{
    "timestamp": "2026-01-08T13:10:44.123+00:00",
    "level": "INFO",
    "logger": "src.models.pricing",
    "function": "calculate_option_price",
    "line": 142,
    "message": "Black-Scholes calculation completed",
    "event_type": "CALCULATION",  # CALCULATION, DATA_ACCESS, ERROR, etc.
    "user_id": "analyst_123",
    "session_id": "550e8400-e29b-41d4-a716-446655440000",
    "execution_time_ms": 45.2,
    "data": {
        "instrument_id": "OPT_AAPL_20260115_150C",
        "spot_price": 145.50,
        "strike": 150.00,
        "volatility": 0.25,
        "result": 3.45,
        "model_version": "bs_v1.2.3"
    }
}
```

#### Log Retention and Archival
- **Active Logs**: Keep in `logs/` directory
- **Archived Logs**: Move to `logs/archive/` after rotation
- **Retention Policy**:
  - Audit logs: Minimum 7 years (or per regulatory requirements)
  - Application logs: Minimum 90 days
  - Error logs: Minimum 1 year
  - Performance logs: Minimum 30 days
- **Archival Format**: Compress with gzip, preserve timestamps in filename
- **Access Controls**: Restrict access to logs based on role (read-only for analysts, read-write for admins)

#### Performance Considerations
- Use asynchronous logging for high-frequency operations
- Buffer log writes (flush every 1 second or on error)
- For performance-critical paths, use conditional logging: `if logger.isEnabledFor(logging.DEBUG)`
- Consider separate log files for high-volume debug logging
- Monitor log file sizes and disk usage

#### Example Usage

**Basic logging in a module**:
```python
import logging
from typing import Dict, Any
from decimal import Decimal

logger = logging.getLogger(__name__)

def calculate_price(params: Dict[str, Any]) -> Decimal:
    """Calculate option price with comprehensive audit logging."""
    logger.info(
        "Starting price calculation",
        extra={
            "event_type": "CALCULATION_START",
            "instrument_id": params.get("instrument_id"),
            "model": "Black-Scholes",
        }
    )
    
    try:
        # Perform calculation
        result = Decimal("3.45")  # Placeholder
        
        logger.info(
            "Price calculation completed",
            extra={
                "event_type": "CALCULATION_COMPLETE",
                "instrument_id": params.get("instrument_id"),
                "result": float(result),
                "input_params": params,  # Ensure no sensitive data
            }
        )
        
        return result
        
    except Exception as e:
        logger.error(
            f"Price calculation failed: {str(e)}",
            extra={
                "event_type": "CALCULATION_ERROR",
                "instrument_id": params.get("instrument_id"),
                "error_type": type(e).__name__,
            },
            exc_info=True  # Include full stack trace
        )
        raise
```

**Logging configuration should be centralized** in `src/utils/logging_config.py` (see template in Common Patterns section below).

#### Testing Logging
- Use pytest with `caplog` fixture or `unittest.mock` to capture log output
- Verify that critical operations generate expected log entries
- Test log rotation and archival mechanisms
- Validate log format and required fields
- Example with pytest:
```python
import pytest
import logging
from src.models.pricing import calculate_price


def test_calculation_logs_audit_trail(caplog):
    """Test that pricing calculation creates proper audit log."""
    with caplog.at_level(logging.INFO):
        result = calculate_price({"instrument_id": "TEST_001"})
    
    # Verify audit log was created
    assert "CALCULATION_COMPLETE" in caplog.text
    assert "TEST_001" in caplog.text
    
    # Check structured log fields
    log_records = [r for r in caplog.records if r.levelname == "INFO"]
    assert len(log_records) >= 1
    assert hasattr(log_records[0], "event_type")


def test_error_logging_includes_context(caplog):
    """Test that errors are logged with full context."""
    with caplog.at_level(logging.ERROR):
        with pytest.raises(ValueError):
            calculate_price({"invalid": "params"})
    
    # Verify error was logged
    assert "ERROR" in caplog.text
    error_records = [r for r in caplog.records if r.levelname == "ERROR"]
    assert len(error_records) == 1
    assert error_records[0].exc_info is not None  # Stack trace included
```

#### Monitoring and Alerting
- Configure alerts for ERROR and CRITICAL level logs in production
- Monitor log file growth rates
- Set up automated log analysis for anomaly detection
- Create dashboards for key metrics extracted from logs
- Integrate with centralized logging systems (e.g., ELK stack, Splunk) for enterprise deployments

---

## Required Files Copilot Should Maintain

Copilot should help create and keep these files consistent with the project structure:

### 1. `.gitignore`
Must ignore:
```
# Virtual environments
.venv/
venv/
env/

# Data directories
inputs/
outputs/
logs/

# Python artifacts
__pycache__/
*.py[cod]
*$py.class
*.so
*.egg-info/
dist/
build/
.eggs/

# Type checking and linting caches
.mypy_cache/
.pytest_cache/
.ruff_cache/
.hypothesis/

# Jupyter
.ipynb_checkpoints/
*.ipynb_backup

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Sensitive files
*.key
*.pem
credentials.json
secrets.yaml

# Note: Do NOT ignore these uv files - they should be committed:
# - uv.lock (lockfile for reproducible installs)
# - .python-version (Python version specification)
```

### 2. `pyproject.toml`

This is the **single source of truth** for project metadata, dependencies, and tool configuration. uv uses this file directly—no separate `requirements.txt` files needed.

```toml
[project]
name = "quant-toolkit"
version = "0.1.0"
description = "Quantitative finance toolkit"
readme = "README.md"
requires-python = ">=3.11"
dependencies = [
    "numpy>=1.24",
    "pandas>=2.0",
    "scipy>=1.11",
    "scikit-learn>=1.3",
    "matplotlib>=3.7",
    "seaborn>=0.12",
    "python-dateutil>=2.8",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4",
    "pytest-cov>=4.1",
    "pytest-mock>=3.11",
    "pytest-xdist>=3.3",
    "hypothesis>=6.82",
    "black>=23.7",
    "isort>=5.12",
    "mypy>=1.5",
    "ruff>=0.1",
    "pre-commit>=3.3",
]
notebook = [
    "jupyter>=1.0",
    "ipython>=8.14",
    "jupyterlab>=4.0",
]

[project.scripts]
# Define CLI entry points here
# quant-cli = "quant_toolkit.cli:main"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/quant_toolkit"]

# uv-specific configuration
[tool.uv]
dev-dependencies = [
    "pytest>=7.4",
    "pytest-cov>=4.1",
    "pytest-mock>=3.11",
    "hypothesis>=6.82",
    "black>=23.7",
    "mypy>=1.5",
    "ruff>=0.1",
]

[tool.black]
line-length = 100
target-version = ['py311']

[tool.isort]
profile = "black"
line_length = 100

[tool.mypy]
python_version = "3.11"
strict = true
warn_return_any = true
warn_unused_configs = true

[tool.ruff]
line-length = 100
target-version = "py311"
select = ["E", "F", "I", "N", "W", "UP"]

[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
python_classes = ["Test*"]
python_functions = ["test_*"]
markers = [
    "unit: Fast unit tests",
    "integration: Integration tests",
    "slow: Slow tests (Monte Carlo, backtests)",
    "regression: Regression tests against known values",
]
addopts = [
    "-v",
    "--strict-markers",
    "--cov=src",
    "--cov-report=term-missing",
    "--tb=short",
]
```

### 3. `.python-version`

Specifies the Python version for the project. uv reads this file when creating virtual environments:
```
3.11
```

### 4. `uv.lock`

This lockfile is **automatically generated and managed by uv**. It contains exact resolved versions of all dependencies for reproducible installs across environments.

**Important**:
- ✅ **Commit to version control** - ensures reproducible builds
- ❌ **Never edit manually** - let uv manage this file
- 🔄 **Updated automatically** when running `uv add`, `uv remove`, or `uv lock`

### 5. Dependency Management with uv

**uv replaces pip and requirements.txt files** with a modern, fast workflow:

#### Common Commands
```bash
# Initialize a new project
uv init quant-project
cd quant-project

# Add a production dependency
uv add numpy pandas scipy

# Add a development dependency
uv add --dev pytest pytest-cov black ruff

# Add an optional dependency group
uv add --optional notebook jupyter jupyterlab

# Remove a dependency
uv remove seaborn

# Update a specific package to latest compatible version
uv lock --upgrade-package pandas

# Update all dependencies
uv lock --upgrade

# Sync environment with lockfile (install all dependencies)
uv sync

# Sync including dev dependencies
uv sync --dev

# Run a command in the project environment
uv run python scripts/run_backtest.py
uv run pytest

# Run a script defined in pyproject.toml
uv run quant-cli --help
```

#### Migrating from requirements.txt
If you have existing requirements files, migrate to uv:
```bash
# Import dependencies from requirements.txt
uv add -r requirements.txt

# Import dev dependencies
uv add --dev -r requirements-dev.txt

# Then remove the old files (they're now in pyproject.toml)
rm requirements.txt requirements-dev.txt
```

### 6. `README.md`
Must contain:
```markdown
# Project Title

Brief description of the quantitative finance project.

## Overview
- Purpose and scope
- Key features and capabilities
- Target use cases

## Setup

### Prerequisites
- Python 3.11+
- Git
- uv (recommended) or pip

### Installing uv
```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Or with Homebrew (macOS)
brew install uv

# Or with pip
pip install uv
```

### Installation
```bash
# Clone repository
git clone <repo-url>
cd <project-dir>

# Create virtual environment and install dependencies (one command)
uv sync --dev

# Activate virtual environment (optional - uv run handles this automatically)
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

## Usage

### Basic Example
```python
from quant_toolkit.models import PricingModel

model = PricingModel()
result = model.calculate()
```

### Running Scripts
```bash
# Using uv run (manages environment automatically)
uv run python scripts/run_backtest.py --config config/backtest_config.json

# Or with activated environment
python scripts/run_backtest.py --config config/backtest_config.json
```

## Testing

### Run all tests
```bash
uv run pytest
```

### Run with coverage
```bash
uv run pytest --cov=src --cov-report=html
```

### Run specific test suite
```bash
uv run pytest tests/unit/test_pricing.py -v
```

## Development

### Adding dependencies
```bash
# Add production dependency
uv add requests

# Add development dependency
uv add --dev hypothesis
```

### Code formatting
```bash
uv run black src/ tests/
uv run isort src/ tests/
```

### Type checking
```bash
uv run mypy src/
```

### Linting
```bash
uv run ruff check src/ tests/
```

## Project Structure
- `src/quant_toolkit/`: Source code
- `tests/`: Test suites
- `notebooks/`: Research notebooks
- `scripts/`: Production scripts
- `config/`: Configuration files
- `docs/`: Documentation
- `pyproject.toml`: Project configuration and dependencies
- `uv.lock`: Dependency lockfile (commit to Git)

## Contributing
- Follow PEP 8 style guide
- Write tests for new features
- Update documentation
- Use pre-commit hooks: `uv run pre-commit install`

## References
- [Academic papers or industry standards]
- [Internal documentation links]
```

### 6. `.pre-commit-config.yaml`
```yaml
repos:
  - repo: https://github.com/psf/black
    rev: 23.7.0
    hooks:
      - id: black
        language_version: python3.11

  - repo: https://github.com/pycqa/isort
    rev: 5.12.0
    hooks:
      - id: isort

  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files

  - repo: https://github.com/charliermarsh/ruff-pre-commit
    rev: v0.0.285
    hooks:
      - id: ruff
```

---

## Interaction Style for Copilot

When responding in this repository:

### Response Format
- Prefer **complete, runnable examples** that:
  - Fit the folder structure
  - Include required imports (group by: stdlib, third-party, local)
  - Include or reference corresponding tests
  - Show example usage
- For financial algorithms, include:
  - Mathematical notation or formula in docstrings
  - Numerical example with expected output
  - Edge case handling
  - Performance characteristics (time complexity)

### Communication Style
- Assume the user is a **quantitative finance professional** with:
  - Strong mathematical background
  - Understanding of financial markets and instruments
  - Professional software engineering knowledge
- Avoid over-explaining financial concepts or basic programming
- Be **opinionated and decisive**:
  - Prefer object-oriented designs over procedural scripts
  - Use `pytest` as the standard testing framework with fixtures and parametrization
  - Prefer improvements that increase clarity, type safety, test coverage, and performance
  - Prefer industry-standard libraries over custom implementations

### Financial Context Awareness
- When implementing pricing models, reference industry standards:
  - Black-Scholes for European options
  - Monte Carlo for path-dependent derivatives
  - Hull-White for interest rate models
- For risk calculations, follow industry conventions:
  - VaR and CVaR methodologies
  - Greek calculations (Delta, Gamma, Vega, Theta, Rho)
  - Stress testing and scenario analysis
- For portfolio optimization:
  - Mean-variance optimization (Markowitz)
  - Risk parity approaches
  - Factor models (Fama-French, etc.)

### Conflict Resolution
If a user request conflicts with these instructions, Copilot should:
1. Briefly note the conflict
2. Propose a solution that still aligns as much as possible with:
   - The OOP design paradigm
   - The `src/` + `tests/` + uv/pip-installable structure
   - Financial best practices and industry standards
   - Regulatory and compliance considerations (transparency, auditability)

---

## Security & Compliance

### Data Handling
- **Never commit**:
  - Proprietary market data
  - Client information
  - API keys or credentials
  - Internal risk parameters or P&L data
- Use environment variables or secure vaults for sensitive configuration
- Implement data access controls and audit logging where appropriate

### Code Review
- All code must be peer-reviewed before merging
- Document any assumptions or approximations
- Flag any potential numerical instability or performance bottlenecks
- Ensure compliance with internal Bank of America coding standards

### Reproducibility
- Pin exact dependency versions in production environments
- Document data sources and versions
- Log all model parameters and random seeds
- Version control configuration files

---

## Common Patterns for Financial Projects

### 1. Pricing Model Template
```python
from abc import ABC, abstractmethod
from typing import Dict, Any
from decimal import Decimal
import numpy as np

class PricingModel(ABC):
    """Base class for financial pricing models.
    
    Attributes:
        model_params: Dictionary of model parameters.
    """
    
    def __init__(self, model_params: Dict[str, Any]) -> None:
        self._validate_params(model_params)
        self.model_params = model_params
    
    @abstractmethod
    def _validate_params(self, params: Dict[str, Any]) -> None:
        """Validate model parameters."""
        pass
    
    @abstractmethod
    def price(self, market_data: Dict[str, Any]) -> Decimal:
        """Calculate the price.
        
        Args:
            market_data: Current market data.
            
        Returns:
            The calculated price.
            
        Raises:
            CalculationError: If pricing fails.
        """
        pass
```

### 2. Data Loader Template
```python
from pathlib import Path
import pandas as pd
from typing import Optional

class MarketDataLoader:
    """Load and validate market data.
    
    Attributes:
        data_dir: Directory containing input data.
    """
    
    def __init__(self, data_dir: Path) -> None:
        self.data_dir = data_dir
    
    def load_prices(
        self, 
        symbol: str,
        start_date: Optional[pd.Timestamp] = None,
        end_date: Optional[pd.Timestamp] = None
    ) -> pd.DataFrame:
        """Load price data for a symbol.
        
        Args:
            symbol: Ticker symbol.
            start_date: Optional start date for filtering.
            end_date: Optional end date for filtering.
            
        Returns:
            DataFrame with OHLCV data.
            
        Raises:
            DataValidationError: If data is invalid or missing.
        """
        # Implementation
        pass
```

### 3. Analytics Engine Template
```python
import numpy as np
import pandas as pd
from typing import Dict

class RiskAnalytics:
    """Calculate risk metrics for a portfolio.
    
    Attributes:
        confidence_level: Confidence level for VaR calculations.
    """
    
    def __init__(self, confidence_level: float = 0.95) -> None:
        if not 0 < confidence_level < 1:
            raise ValueError("Confidence level must be between 0 and 1")
        self.confidence_level = confidence_level
    
    def calculate_var(self, returns: pd.Series) -> float:
        """Calculate Value at Risk.
        
        Args:
            returns: Time series of returns.
            
        Returns:
            VaR at the specified confidence level.
            
        Notes:
            Uses historical simulation method.
        """
        return np.percentile(returns, (1 - self.confidence_level) * 100)
```

### 4. Logging Configuration Template

**File: `src/utils/logging_config.py`**

This is the **required** centralized logging configuration for all projects:

```python
"""Centralized logging configuration for audit and compliance.

This module configures logging to meet regulatory requirements:
- Structured logging with timestamps
- Multiple log files by severity and purpose
- Automatic rotation with retention policies
- Audit trail capabilities

Usage:
    Import and call setup_logging() at application startup:
    
    from src.utils.logging_config import setup_logging
    
    setup_logging(log_level="INFO", environment="production")
"""

import logging
import logging.handlers
import json
import sys
from pathlib import Path
from typing import Optional, Dict, Any
from datetime import datetime, timezone
import os


class StructuredFormatter(logging.Formatter):
    """JSON formatter for structured logging with audit trail support."""
    
    def format(self, record: logging.LogRecord) -> str:
        """Format log record as JSON.
        
        Args:
            record: Log record to format.
            
        Returns:
            JSON-formatted log string.
        """
        # Build base log entry
        log_entry = {
            "timestamp": datetime.fromtimestamp(
                record.created, tz=timezone.utc
            ).isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "module": record.module,
            "function": record.funcName,
            "line": record.lineno,
            "message": record.getMessage(),
        }
        
        # Add thread/process info for debugging
        if record.levelno >= logging.DEBUG:
            log_entry["thread"] = record.thread
            log_entry["process"] = record.process
        
        # Add exception info if present
        if record.exc_info:
            log_entry["exception"] = self.formatException(record.exc_info)
        
        # Add extra fields from logger.info(..., extra={...})
        if hasattr(record, "event_type"):
            log_entry["event_type"] = record.event_type
        if hasattr(record, "user_id"):
            log_entry["user_id"] = record.user_id
        if hasattr(record, "session_id"):
            log_entry["session_id"] = record.session_id
        if hasattr(record, "execution_time_ms"):
            log_entry["execution_time_ms"] = record.execution_time_ms
        if hasattr(record, "data"):
            log_entry["data"] = record.data
        
        return json.dumps(log_entry, default=str)


class HumanReadableFormatter(logging.Formatter):
    """Human-readable formatter for console output."""
    
    def __init__(self) -> None:
        super().__init__(
            fmt=(
                "%(asctime)s | %(levelname)-8s | "
                "%(name)s:%(funcName)s:%(lineno)d | %(message)s"
            ),
            datefmt="%Y-%m-%d %H:%M:%S",
        )


def setup_logging(
    log_level: str = "INFO",
    environment: str = "development",
    log_dir: Optional[Path] = None,
    enable_console: bool = True,
) -> None:
    """Configure application-wide logging.
    
    This function must be called once at application startup before any
    logging occurs. It configures:
    - Multiple log files with rotation
    - Structured JSON logging for machine parsing
    - Console logging for development
    - Appropriate retention policies
    
    Args:
        log_level: Minimum log level (DEBUG, INFO, WARNING, ERROR, CRITICAL).
        environment: Deployment environment (development, staging, production).
        log_dir: Directory for log files (default: ./logs/).
        enable_console: Whether to log to console (True for dev, False for prod).
    
    Example:
        >>> setup_logging(log_level="INFO", environment="production")
        >>> logger = logging.getLogger(__name__)
        >>> logger.info("Application started")
    """
    # Create logs directory
    if log_dir is None:
        log_dir = Path("logs")
    log_dir.mkdir(exist_ok=True)
    
    # Create archive subdirectory
    archive_dir = log_dir / "archive"
    archive_dir.mkdir(exist_ok=True)
    
    # Get root logger
    root_logger = logging.getLogger()
    root_logger.setLevel(getattr(logging, log_level.upper()))
    
    # Remove existing handlers to avoid duplicates
    root_logger.handlers.clear()
    
    # Create formatters
    json_formatter = StructuredFormatter()
    human_formatter = HumanReadableFormatter()
    
    # 1. Application log - All logs (INFO and above)
    app_handler = logging.handlers.TimedRotatingFileHandler(
        filename=log_dir / "application.log",
        when="midnight",
        interval=1,
        backupCount=90,  # Keep 90 days
        encoding="utf-8",
        utc=True,
    )
    app_handler.setLevel(logging.INFO)
    app_handler.setFormatter(json_formatter)
    app_handler.suffix = "%Y-%m-%d"  # Append date to rotated files
    root_logger.addHandler(app_handler)
    
    # 2. Audit log - INFO level for compliance tracking
    audit_handler = logging.handlers.TimedRotatingFileHandler(
        filename=log_dir / "audit.log",
        when="midnight",
        interval=1,
        backupCount=2555,  # Keep 7 years for regulatory compliance
        encoding="utf-8",
        utc=True,
    )
    audit_handler.setLevel(logging.INFO)
    audit_handler.setFormatter(json_formatter)
    audit_handler.suffix = "%Y-%m-%d"
    # Add filter to only log events with event_type (audit events)
    audit_handler.addFilter(lambda record: hasattr(record, "event_type"))
    root_logger.addHandler(audit_handler)
    
    # 3. Error log - ERROR and above only
    error_handler = logging.handlers.TimedRotatingFileHandler(
        filename=log_dir / "error.log",
        when="midnight",
        interval=1,
        backupCount=365,  # Keep 1 year
        encoding="utf-8",
        utc=True,
    )
    error_handler.setLevel(logging.ERROR)
    error_handler.setFormatter(json_formatter)
    error_handler.suffix = "%Y-%m-%d"
    root_logger.addHandler(error_handler)
    
    # 4. Performance log - Performance metrics only
    perf_handler = logging.handlers.TimedRotatingFileHandler(
        filename=log_dir / "performance.log",
        when="midnight",
        interval=1,
        backupCount=30,  # Keep 30 days
        encoding="utf-8",
        utc=True,
    )
    perf_handler.setLevel(logging.DEBUG)
    perf_handler.setFormatter(json_formatter)
    perf_handler.suffix = "%Y-%m-%d"
    # Filter for performance events
    perf_handler.addFilter(
        lambda record: hasattr(record, "execution_time_ms")
    )
    root_logger.addHandler(perf_handler)
    
    # 5. Console handler (for development)
    if enable_console:
        console_handler = logging.StreamHandler(sys.stdout)
        console_handler.setLevel(logging.DEBUG if environment == "development" else logging.INFO)
        console_handler.setFormatter(human_formatter)
        root_logger.addHandler(console_handler)
    
    # Log startup
    startup_logger = logging.getLogger(__name__)
    startup_logger.info(
        f"Logging configured",
        extra={
            "event_type": "SYSTEM_STARTUP",
            "data": {
                "log_level": log_level,
                "environment": environment,
                "log_dir": str(log_dir),
                "console_enabled": enable_console,
            },
        },
    )


def get_logger(name: str) -> logging.Logger:
    """Get a logger instance with the given name.
    
    Args:
        name: Logger name (typically __name__).
    
    Returns:
        Configured logger instance.
    
    Example:
        >>> logger = get_logger(__name__)
        >>> logger.info("Processing started")
    """
    return logging.getLogger(name)


class AuditLogger:
    """Specialized logger for audit trail events.
    
    This class provides convenience methods for logging events that require
    audit trails for compliance purposes.
    """
    
    def __init__(self, logger_name: str) -> None:
        self.logger = logging.getLogger(logger_name)
    
    def log_calculation(
        self,
        operation: str,
        inputs: Dict[str, Any],
        result: Any,
        execution_time_ms: float,
        user_id: Optional[str] = None,
    ) -> None:
        """Log a financial calculation for audit trail.
        
        Args:
            operation: Name of the calculation (e.g., "Black-Scholes Pricing").
            inputs: Input parameters used in calculation.
            result: Calculation result.
            execution_time_ms: Execution time in milliseconds.
            user_id: Optional user identifier.
        """
        self.logger.info(
            f"Calculation: {operation}",
            extra={
                "event_type": "CALCULATION",
                "user_id": user_id or "system",
                "execution_time_ms": execution_time_ms,
                "data": {
                    "operation": operation,
                    "inputs": inputs,
                    "result": result,
                },
            },
        )
    
    def log_data_access(
        self,
        source: str,
        operation: str,
        record_count: int,
        user_id: Optional[str] = None,
    ) -> None:
        """Log data access for audit trail.
        
        Args:
            source: Data source (file path, database, API).
            operation: Type of operation (READ, WRITE, DELETE).
            record_count: Number of records accessed.
            user_id: Optional user identifier.
        """
        self.logger.info(
            f"Data access: {operation} from {source}",
            extra={
                "event_type": "DATA_ACCESS",
                "user_id": user_id or "system",
                "data": {
                    "source": source,
                    "operation": operation,
                    "record_count": record_count,
                },
            },
        )
    
    def log_parameter_change(
        self,
        parameter_name: str,
        old_value: Any,
        new_value: Any,
        user_id: Optional[str] = None,
    ) -> None:
        """Log parameter or configuration change.
        
        Args:
            parameter_name: Name of the parameter changed.
            old_value: Previous value.
            new_value: New value.
            user_id: Optional user identifier.
        """
        self.logger.warning(
            f"Parameter changed: {parameter_name}",
            extra={
                "event_type": "PARAMETER_CHANGE",
                "user_id": user_id or "system",
                "data": {
                    "parameter": parameter_name,
                    "old_value": old_value,
                    "new_value": new_value,
                },
            },
        )


# Example usage in application startup (e.g., src/__init__.py or main script)
if __name__ == "__main__":
    # Configure logging at startup
    setup_logging(
        log_level="INFO",
        environment=os.getenv("ENVIRONMENT", "development"),
        enable_console=True,
    )
    
    # Use in code
    logger = get_logger(__name__)
    logger.info("Application initialized")
    
    # Use audit logger
    audit = AuditLogger(__name__)
    audit.log_calculation(
        operation="Option Pricing",
        inputs={"spot": 100, "strike": 105, "volatility": 0.2},
        result=3.45,
        execution_time_ms=12.5,
        user_id="analyst_001",
    )
```

**Usage in Application Code**:

```python
# In any module (e.g., src/models/pricing.py)
import logging
import time
from typing import Dict, Any
from decimal import Decimal

logger = logging.getLogger(__name__)

def calculate_option_price(params: Dict[str, Any]) -> Decimal:
    """Calculate option price with full audit logging."""
    start_time = time.perf_counter()
    
    logger.info(
        "Starting option price calculation",
        extra={
            "event_type": "CALCULATION_START",
            "data": {
                "instrument_id": params.get("instrument_id"),
                "model": "Black-Scholes",
            },
        },
    )
    
    try:
        # Perform calculation
        result = Decimal("3.45")  # Actual calculation here
        
        execution_time = (time.perf_counter() - start_time) * 1000
        
        logger.info(
            "Option price calculation completed",
            extra={
                "event_type": "CALCULATION_COMPLETE",
                "execution_time_ms": execution_time,
                "data": {
                    "instrument_id": params.get("instrument_id"),
                    "spot": params.get("spot"),
                    "strike": params.get("strike"),
                    "volatility": params.get("volatility"),
                    "result": float(result),
                    "model_version": "1.0.0",
                },
            },
        )
        
        return result
        
    except Exception as e:
        logger.error(
            f"Option price calculation failed: {str(e)}",
            extra={
                "event_type": "CALCULATION_ERROR",
                "data": {
                    "instrument_id": params.get("instrument_id"),
                    "error_type": type(e).__name__,
                    "inputs": params,
                },
            },
            exc_info=True,
        )
        raise
```

---

## Summary

These enhanced instructions maintain the core principles of the original document while adding:

1. **Financial domain expertise**: Specific guidance for quant finance use cases
2. **Enhanced folder structure**: Added `notebooks/`, `scripts/`, and `docs/`
3. **Financial best practices**: Precision handling, market conventions, model documentation
4. **Performance optimization**: Vectorization, profiling, caching strategies
5. **Security & compliance**: Data handling, reproducibility, audit trails
6. **Common patterns**: Reusable templates for pricing models, data loaders, and analytics
7. **Extended tooling**: Pre-commit hooks, type checking, advanced testing strategies
8. **Comprehensive documentation**: Examples, references, and mathematical context

These instructions ensure that GitHub Copilot generates code that is:
- **Professional**: Following Bank of America engineering standards
- **Robust**: Well-tested, type-safe, and error-handled
- **Performant**: Optimized for numerical computations
- **Maintainable**: Clear structure, documentation, and reproducibility
- **Domain-appropriate**: Aligned with quantitative finance best practices
