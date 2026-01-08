# GitHub Copilot Project Instructions
## Quantitative Finance Team - Goldman Sachs

These instructions define how Copilot should generate and modify code for quantitative finance projects in this repository.

---

## Project Context

- **Language**: Python 3.11+
- **Paradigm**: Highly object-oriented
  - Favor classes, composition, encapsulation, and clear interfaces
  - Avoid script-style or procedural code except for minimal entrypoints
  - Design for extensibility and reusability across multiple research projects
- **Package Management**: pip with venv (or conda for financial libraries requiring specialized builds)
- **Testing Framework**: unittest (standard library) with pytest as an alternative for complex parametrized tests
- **Packaging**: Installable with `pip install .` using pyproject.toml with src/ layout
- **Repository Host**: GitHub Enterprise (internal) or GitHub (for open-source derivatives)
- **Data Handling**: Pandas, NumPy, and Polars for high-performance operations
- **Financial Domain**: Time-series analysis, risk modeling, portfolio optimization, derivatives pricing, and backtesting

---

## Mandatory Folder Layout

All new files and code must respect this structure:

```
├── .venv/              # Virtual environment (ignored by Git)
├── config/             # Configuration files (e.g., config.json, risk_params.yaml)
├── inputs/             # Input data files - market data, reference data (ignored by Git)
├── outputs/            # Output data/results - reports, charts, positions (ignored by Git)
├── notebooks/          # Jupyter notebooks for research and exploratory analysis
├── scripts/            # Standalone scripts for data pipelines, batch processing
├── src/                # Main package source code (Python package)
│   ├── __init__.py
│   ├── core/           # Core business logic (models, analytics, calculations)
│   ├── data/           # Data access layer (loaders, transformers, validators)
│   ├── models/         # Financial models (pricing, risk, forecasting)
│   ├── analytics/      # Analytics and metrics computation
│   ├── utils/          # Utility functions and helpers
│   └── exceptions.py   # Custom exception definitions
├── tests/              # Unit and integration tests (mirrors src/ structure)
│   ├── unit/
│   ├── integration/
│   └── fixtures/       # Test data and mock objects
├── docs/               # Sphinx or MkDocs documentation
├── .gitignore
├── requirements.txt    # Production dependencies
├── requirements-dev.txt # Development dependencies (testing, linting, formatting)
├── README.md
├── pyproject.toml
└── .pre-commit-config.yaml  # Git hooks for code quality
```

### Rules:
- Place all library/application code under `src/` in a proper Python package
- Place all tests under `tests/`, mirroring the `src/` package structure
- Treat `.venv/`, `inputs/`, and `outputs/` as generated/ignored content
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
- Every non-trivial class or function must have corresponding unittest test cases in `tests/`
- Use the `unittest.TestCase` style with clear method names and assertions
- **Test Coverage Requirements**:
  - Unit tests: >80% code coverage
  - Integration tests for data pipelines and end-to-end workflows
  - Regression tests for financial calculations (compare against known results)
- **Financial Testing Best Practices**:
  - Use fixture data that represents realistic market scenarios
  - Test boundary conditions (zero prices, extreme volatility, edge dates)
  - Validate against known closed-form solutions where available
  - Use property-based testing (hypothesis) for invariants (e.g., put-call parity)
  - Mock external data sources and APIs in unit tests
  - Separate fast unit tests from slow integration tests
- When suggesting new features, also suggest matching tests and how to run them
- Example test command: `python -m unittest discover -s tests/unit -p "test_*.py"`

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

# Python artifacts
__pycache__/
*.py[cod]
*$py.class
*.so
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
```

### 2. `pyproject.toml`
Configure packaging to use `src/` layout:
```toml
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "quant-project"
version = "0.1.0"
description = "Quantitative finance toolkit"
requires-python = ">=3.11"
dependencies = [
    "numpy>=1.24",
    "pandas>=2.0",
    "scipy>=1.11",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.0",
    "black>=23.0",
    "mypy>=1.0",
    "ruff>=0.1.0",
]

[tool.black]
line-length = 100
target-version = ['py311']

[tool.mypy]
python_version = "3.11"
strict = true
warn_return_any = true
warn_unused_configs = true

[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
```

### 3. `requirements.txt`
Core runtime dependencies:
```
numpy>=1.24.0
pandas>=2.0.0
scipy>=1.11.0
scikit-learn>=1.3.0
matplotlib>=3.7.0
seaborn>=0.12.0
python-dateutil>=2.8.0
pytz>=2023.3
```

### 4. `requirements-dev.txt`
Development dependencies:
```
-r requirements.txt
pytest>=7.4.0
pytest-cov>=4.1.0
black>=23.7.0
isort>=5.12.0
mypy>=1.5.0
ruff>=0.0.285
jupyter>=1.0.0
ipython>=8.14.0
pre-commit>=3.3.0
```

### 5. `README.md`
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

### Installation
```bash
# Clone repository
git clone <repo-url>
cd <project-dir>

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Install package in editable mode
pip install -e .
```

## Usage

### Basic Example
```python
from src.models import PricingModel

model = PricingModel()
result = model.calculate()
```

### Running Scripts
```bash
python scripts/run_backtest.py --config config/backtest_config.json
```

## Testing

### Run all tests
```bash
python -m pytest tests/
```

### Run with coverage
```bash
python -m pytest --cov=src --cov-report=html tests/
```

### Run specific test suite
```bash
python -m pytest tests/unit/test_pricing.py
```

## Development

### Code formatting
```bash
black src/ tests/
isort src/ tests/
```

### Type checking
```bash
mypy src/
```

### Linting
```bash
ruff check src/ tests/
```

## Project Structure
- `src/`: Source code
- `tests/`: Test suites
- `notebooks/`: Research notebooks
- `scripts/`: Production scripts
- `config/`: Configuration files
- `docs/`: Documentation

## Contributing
- Follow PEP 8 style guide
- Write tests for new features
- Update documentation
- Use pre-commit hooks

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
  - Prefer `unittest` over alternative testing frameworks (pytest acceptable)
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
   - The `src/` + `tests/` + pip-installable structure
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
- Ensure compliance with internal Goldman Sachs coding standards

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
- **Professional**: Following Goldman Sachs engineering standards
- **Robust**: Well-tested, type-safe, and error-handled
- **Performant**: Optimized for numerical computations
- **Maintainable**: Clear structure, documentation, and reproducibility
- **Domain-appropriate**: Aligned with quantitative finance best practices
