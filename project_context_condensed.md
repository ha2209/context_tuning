# GitHub Copilot Project Instructions
## Quantitative Finance Team

---

## Project Context

- **Language**: Python 3.11+
- **Paradigm**: Object-oriented (classes, composition, clear interfaces)
- **Package Management**: uv (fast, Rust-based installer)
- **Testing**: pytest with fixtures, parametrization
- **Packaging**: `uv sync` with pyproject.toml and src/ layout
- **Data Handling**: Pandas, NumPy, Polars
- **Domain**: Time-series analysis, risk modeling, portfolio optimization, derivatives pricing, backtesting

---

## Folder Layout

```
├── .python-version
├── .venv/
├── config/             # Config files (config.json, risk_params.yaml)
├── inputs/             # Market/reference data (Git ignored)
├── outputs/            # Results, reports, charts (Git ignored)
├── logs/               # Application logs (Git ignored)
├── notebooks/          # Research notebooks
├── scripts/            # Data pipelines, batch processing
├── src/<package_name>/ # Main package
│   ├── __init__.py
│   ├── core/           # Business logic
│   ├── data/           # Data access layer
│   ├── models/         # Financial models
│   ├── analytics/      # Metrics computation
│   ├── utils/          # Helpers (including logging)
│   └── exceptions.py
├── tests/              # mirrors src/ structure
│   ├── conftest.py
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── docs/
├── .gitignore
├── README.md
├── pyproject.toml
├── uv.lock             # Commit for reproducible builds
└── .pre-commit-config.yaml
```

**Rules**: Place code under `src/<pkg>/`, tests under `tests/`. Commit `uv.lock` and `.python-version`. Ignore `.venv/`, `inputs/`, `outputs/`, `logs/`.

---

## Development Standards

### Object-Oriented Design
- Composition over inheritance
- Private attributes with underscore prefix
- SOLID principles (Single Responsibility, Dependency Inversion)
- Use strategy pattern for pricing models, factory pattern for instruments

### Type Hints
Use full type hints on all functions, methods, parameters, and return types. Use `Decimal` for monetary values, `np.ndarray`, `pd.DataFrame` for numerical data.

### Documentation
Google-style docstrings for all public modules, classes, functions:
- Brief description
- Args, Returns, Raises
- Notes for formulas, assumptions, references

### Error Handling
- Use exceptions, not magic return codes
- Custom exceptions: `DataValidationError`, `CalculationError`, `ConfigurationError`, `MarketDataError`
- Validate inputs at API boundaries

### Testing (pytest)

**Core Requirements**:
- Every class/function needs pytest tests
- Use fixtures for setup; `@pytest.mark.parametrize` for scenarios
- Coverage >80% with `pytest-cov`
- Markers: `@pytest.mark.unit`, `@pytest.mark.integration`, `@pytest.mark.slow`, `@pytest.mark.regression`

**Example Test**:
```python
import pytest
from src.models.pricing import BlackScholesModel, OptionType

class TestBlackScholesModel:
    def test_call_option_pricing(self):
        model = BlackScholesModel()
        price = model.price(spot=100.0, strike=100.0, time_to_maturity=1.0,
                           risk_free_rate=0.05, volatility=0.2, option_type=OptionType.CALL)
        assert price == pytest.approx(10.45, rel=0.01)

    @pytest.mark.parametrize("spot,strike,expected", [(100, 100, 10.45), (100, 110, 5.79)])
    def test_multiple_scenarios(self, spot, strike, expected):
        model = BlackScholesModel()
        price = model.price(spot, strike, 1.0, 0.05, 0.2, OptionType.CALL)
        assert price == pytest.approx(expected, rel=0.01)
```

**Example Fixture** (`tests/conftest.py`):
```python
import pytest
import pandas as pd
import numpy as np

@pytest.fixture
def sample_market_data():
    dates = pd.date_range("2025-01-01", "2025-12-31", freq="D")
    np.random.seed(42)
    return pd.DataFrame({
        "date": dates,
        "close": 100 + np.random.randn(len(dates)).cumsum(),
        "volume": np.random.randint(1_000_000, 10_000_000, len(dates)),
    })
```

### Code Quality
- Use `black`, `isort`, `mypy`, `ruff`
- Vectorize with NumPy/Pandas; use `numba` for performance-critical code
- Validate data with assertions or `pandera`

### Financial Standards
- `Decimal` for monetary amounts
- Timezone-aware datetimes; document day count conventions
- Set random seeds for Monte Carlo; version control model parameters

---

## Logging Standards

**Use Python's `logging` module** (never print in production).

**Requirements**:
- Write to `logs/` directory (Git ignored)
- ISO 8601 timestamps with timezone
- Log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Rotate daily; keep audit logs 7+ years, application logs 90 days

**What to Log**:
- All financial calculations (inputs, outputs, timing)
- Data access (source, validation results)
- Errors with full stack traces
- **Never log**: PII, credentials, API keys

**Example**:
```python
import logging
logger = logging.getLogger(__name__)

def calculate_price(params):
    logger.info("Starting calculation", extra={"event_type": "CALC_START", "instrument": params.get("id")})
    try:
        result = compute(params)  # actual calculation
        logger.info("Completed", extra={"event_type": "CALC_COMPLETE", "result": result})
        return result
    except Exception as e:
        logger.error(f"Failed: {e}", extra={"event_type": "CALC_ERROR"}, exc_info=True)
        raise
```

---

## Required Files

### `.gitignore` (essential entries)
```
.venv/
inputs/
outputs/
logs/
__pycache__/
*.py[cod]
.mypy_cache/
.pytest_cache/
.DS_Store
*.key
*.pem
credentials.json
# DO NOT ignore: uv.lock, .python-version
```

### `pyproject.toml` (template)
```toml
[project]
name = "quant-toolkit"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["numpy>=1.24", "pandas>=2.0", "scipy>=1.11"]

[project.optional-dependencies]
dev = ["pytest>=7.4", "pytest-cov>=4.1", "black>=23.7", "mypy>=1.5", "ruff>=0.1"]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.pytest.ini_options]
testpaths = ["tests"]
markers = ["unit", "integration", "slow", "regression"]
addopts = ["-v", "--strict-markers", "--cov=src", "--tb=short"]

[tool.black]
line-length = 100

[tool.mypy]
python_version = "3.11"
strict = true
```

### `.python-version`
```
3.11
```

### uv Commands
```bash
uv sync --dev          # Install all dependencies
uv add numpy           # Add production dependency
uv add --dev pytest    # Add dev dependency
uv run pytest          # Run tests
uv run python script.py
```

---

## Interaction Style

### Response Format
- Provide complete, runnable examples with imports and tests
- Include mathematical notation in docstrings for financial algorithms
- Show edge case handling

### Communication Style
- Assume user is quant finance professional
- Be opinionated: prefer OOP, pytest, industry-standard libraries
- Avoid over-explaining basic concepts

### Financial Context
- Reference industry standards (Black-Scholes, VaR, Greeks, Markowitz)
- Follow market conventions for dates, day counts, currencies

### Conflict Resolution
If request conflicts with these instructions:
1. Note the conflict
2. Propose solution aligned with OOP design, src/tests structure, and compliance

---

## Security & Compliance

- Never commit: market data, client info, API keys, P&L data
- Use environment variables for secrets
- Peer review all code
- Document assumptions; log model parameters and random seeds

---

## Common Patterns

### Pricing Model Template
```python
from abc import ABC, abstractmethod
from decimal import Decimal

class PricingModel(ABC):
    @abstractmethod
    def price(self, market_data: dict) -> Decimal:
        pass
```

### Data Loader Template
```python
from pathlib import Path
import pandas as pd

class MarketDataLoader:
    def __init__(self, data_dir: Path) -> None:
        self.data_dir = data_dir

    def load_prices(self, symbol: str) -> pd.DataFrame:
        # Load and validate OHLCV data
        pass
```

### Risk Analytics Template
```python
import numpy as np
import pandas as pd

class RiskAnalytics:
    def __init__(self, confidence_level: float = 0.95) -> None:
        self.confidence_level = confidence_level

    def calculate_var(self, returns: pd.Series) -> float:
        return np.percentile(returns, (1 - self.confidence_level) * 100)
```

---

## Summary

Copilot-generated code must be:
- **Professional**: Enterprise engineering standards
- **Robust**: Well-tested, type-safe, proper error handling
- **Performant**: Optimized for numerical computations
- **Maintainable**: Clear structure, documentation, reproducibility
- **Domain-appropriate**: Aligned with quantitative finance best practices
