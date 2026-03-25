# Balance Sheet Reconciliation Agent

## Project Overview

An AI-powered agent that automates balance sheet reconciliation for accountants. The agent ingests financial data from multiple sources, matches transactions, identifies discrepancies, and produces reconciliation reports.

## Tech Stack

- **Language:** Python 3.11+
- **AI Framework:** Anthropic Claude API (`anthropic` SDK) with tool use for structured reasoning
- **Data Processing:** pandas, openpyxl
- **Database:** SQLite (local) / PostgreSQL (production)
- **File Formats:** CSV, Excel (.xlsx), PDF (via extraction)
- **Testing:** pytest
- **Linting:** ruff

## Project Structure

```
AgentClaude/
├── CLAUDE.md              # This file - project conventions
├── plan.md                # Implementation plan
├── src/
│   ├── agent/             # Core agent logic
│   │   ├── reconciler.py  # Main reconciliation agent
│   │   ├── tools.py       # Agent tool definitions
│   │   └── prompts.py     # System prompts and templates
│   ├── ingestion/         # Data ingestion modules
│   │   ├── csv_loader.py
│   │   ├── excel_loader.py
│   │   └── pdf_extractor.py
│   ├── matching/          # Transaction matching engine
│   │   ├── matcher.py     # Core matching algorithms
│   │   └── rules.py       # Configurable matching rules
│   ├── models/            # Data models
│   │   ├── transaction.py
│   │   ├── account.py
│   │   └── reconciliation.py
│   ├── reports/           # Report generation
│   │   ├── generator.py
│   │   └── templates/
│   └── utils/             # Shared utilities
│       ├── config.py
│       └── validators.py
├── tests/
│   ├── test_ingestion/
│   ├── test_matching/
│   ├── test_agent/
│   └── fixtures/          # Sample financial data for tests
├── config/
│   └── settings.yaml      # App configuration
├── requirements.txt
└── pyproject.toml
```

## Conventions

- Use type hints on all function signatures
- Follow PEP 8 style; enforce with ruff
- All monetary values use `Decimal` — never `float`
- Dates use `datetime.date`, timestamps use `datetime.datetime` (UTC)
- Log with `logging` module, never `print()`
- Environment-specific config via `settings.yaml` + env vars
- Tests must cover matching logic thoroughly — financial accuracy is critical

## Key Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run tests
pytest tests/ -v

# Run the agent
python -m src.agent.reconciler

# Lint
ruff check src/ tests/
```

## Important Notes

- Financial data is sensitive — never log full account numbers or PII
- All reconciliation results must be auditable (store reasoning traces)
- Matching tolerances are configurable per account type
- The agent should always flag uncertain matches for human review rather than auto-approving
