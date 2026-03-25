# Balance Sheet Reconciliation Agent — Implementation Plan

## Goal

Build an AI agent that automates balance sheet reconciliation by:
1. Ingesting financial data from multiple sources (GL, bank statements, subledgers)
2. Matching corresponding transactions across sources
3. Identifying and categorizing discrepancies
4. Generating reconciliation reports with explanations
5. Flagging unresolved items for human review

---

## Phase 1: Foundation (Data Models & Ingestion)

### 1.1 Project Setup
- [ ] Initialize Python project with `pyproject.toml`
- [ ] Set up dependencies: `anthropic`, `pandas`, `openpyxl`, `pdfplumber`, `pyyaml`
- [ ] Create directory structure per CLAUDE.md
- [ ] Configure ruff and pytest

### 1.2 Data Models
- [ ] `Transaction` — amount (Decimal), date, description, reference, source, account code
- [ ] `Account` — code, name, type (asset/liability/equity), expected balance direction
- [ ] `ReconciliationResult` — matched pairs, unmatched items, discrepancies, status, notes

### 1.3 Data Ingestion
- [ ] CSV loader — parse bank statements and GL exports
- [ ] Excel loader — parse multi-sheet workbooks (common in accounting)
- [ ] PDF extractor — extract tabular data from bank PDFs using `pdfplumber`
- [ ] Unified ingestion interface that normalizes all sources into `Transaction` objects
- [ ] Input validation: reject malformed data, flag missing fields

---

## Phase 2: Matching Engine

### 2.1 Rule-Based Matching
- [ ] Exact match — same amount, date, and reference
- [ ] Amount match — same amount within configurable date tolerance
- [ ] Fuzzy match — similar amounts (within threshold) with description similarity
- [ ] One-to-many match — one GL entry maps to multiple bank transactions (or vice versa)
- [ ] Net-off match — group of transactions that net to a GL entry

### 2.2 Configurable Rules
- [ ] YAML-based rule configuration per account type
- [ ] Tolerance settings: amount threshold (e.g., ±$0.05), date window (e.g., ±3 days)
- [ ] Priority ordering for rule application

### 2.3 Matching Output
- [ ] Categorize results: matched, partially matched, unmatched, timing differences
- [ ] Confidence score for each match (high/medium/low)
- [ ] Store match reasoning for audit trail

---

## Phase 3: AI Agent (Claude Integration)

### 3.1 Agent Core
- [ ] Set up Anthropic client with tool use
- [ ] System prompt: accounting domain knowledge, reconciliation procedures
- [ ] Conversation loop for multi-step reconciliation workflow

### 3.2 Agent Tools
Define tools the agent can invoke:
- [ ] `load_data(source, file_path)` — ingest a data file
- [ ] `run_matching(account_code, rules)` — execute matching engine
- [ ] `get_unmatched_items(account_code)` — retrieve unresolved items
- [ ] `investigate_discrepancy(item_id)` — analyze a specific discrepancy
- [ ] `classify_discrepancy(item_id, category, notes)` — categorize a finding
- [ ] `generate_report(account_code, format)` — produce reconciliation report

### 3.3 Agent Reasoning
- [ ] Agent analyzes unmatched items and suggests explanations:
  - Timing differences (in-transit items)
  - Rounding differences
  - Missing entries (one side only)
  - Duplicate entries
  - Mispostings (wrong account)
- [ ] Agent proposes adjusting journal entries when appropriate
- [ ] Agent flags items requiring human judgment

---

## Phase 4: Reporting

### 4.1 Reconciliation Report
- [ ] Summary: opening balance, adjustments, closing balance per source, variance
- [ ] Matched items section with match method used
- [ ] Unmatched items section with agent's analysis
- [ ] Proposed adjustments section

### 4.2 Output Formats
- [ ] Console summary (for interactive use)
- [ ] Excel report (standard accounting format)
- [ ] JSON output (for integration with other systems)

### 4.3 Audit Trail
- [ ] Log every agent decision with reasoning
- [ ] Store full reconciliation history in database
- [ ] Support re-running reconciliation with different parameters

---

## Phase 5: Polish & Production Readiness

### 5.1 Error Handling
- [ ] Graceful handling of malformed input files
- [ ] Retry logic for API calls
- [ ] Clear error messages for accountants (non-technical language)

### 5.2 Configuration
- [ ] `settings.yaml` for account mappings, tolerances, API keys
- [ ] Environment variable overrides for secrets
- [ ] Per-client configuration profiles

### 5.3 Testing
- [ ] Unit tests for each matching algorithm
- [ ] Integration tests with sample reconciliation scenarios
- [ ] Edge cases: zero-amount entries, foreign currency, negative balances
- [ ] Test fixtures with realistic accounting data

### 5.4 Security
- [ ] No PII in logs
- [ ] Secure API key storage
- [ ] Input sanitization for file uploads

---

## Key Accounting Concepts the Agent Must Handle

| Concept | Description |
|---|---|
| **Timing differences** | Transactions recorded in different periods across sources |
| **Outstanding checks** | Checks issued but not yet cleared at the bank |
| **Deposits in transit** | Deposits recorded in GL but not yet on bank statement |
| **Bank charges/interest** | Items on bank statement not yet in GL |
| **NSF checks** | Returned checks that need GL adjustment |
| **Intercompany entries** | Transactions between related entities |
| **Foreign currency** | FX differences between booking and settlement |

---

## Success Criteria

- Correctly matches >95% of transactions that have a true counterpart
- Flags all genuine discrepancies (zero false negatives on material items)
- Reduces manual reconciliation time by 70%+
- Produces audit-ready reports accepted by accounting teams
- Agent explanations are clear enough for junior accountants to action
