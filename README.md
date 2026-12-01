# LienBond Open Statutory Schedules & Benchmarks

Canonical Source: [LienBond](https://lienbond.com/)
Live Benchmarks Hub: [LienBond 2026 Benchmarks](https://lienbond.com/benchmarks/)

This repository publishes versioned, deterministic statutory thresholds, verified 2026 benchmarks, and a zero-dependency read-only MCP server used by LienBond calculators.

## Included Datasets

- `datasets/statutory_schedules.json` (19 verified rows)
- `datasets/statutory_schedules.csv` (tabular export of the same schedule)
- `datasets/benchmarks.json` (20 verified benchmark rows)
- `datasets/benchmarks.csv` (tabular benchmark export)
- `mcp_server.py` (standalone pure-stdlib JSON-RPC 2.0 MCP server over stdio)
- `pyproject.toml` (PEP 621 package metadata with zero external dependencies)

## Local MCP Server Configuration (Claude Desktop / Cursor)

Add this snippet to `claude_desktop_config.json` or `.cursor/mcp.json` (set `cwd` to this bundle folder):

```json
{
  "mcpServers": {
    "lienbond-statutory": {
      "command": "python3",
      "args": [
        "mcp_server.py"
      ]
    }
  }
}
```

## Official Primary-Source Citations

- **FAR 28.101-2** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **SFAA / Commercial Surety Underwriting Rate Benchmarks** ([Primary Source](https://www.surety.org/))
- **40 U.S.C. 3141 / 29 CFR 5.5** ([Primary Source](https://www.dol.gov/agencies/whd/government-contracts/construction))
- **FAR 28.102-1(b)** ([Primary Source](https://www.acquisition.gov/far/28.102-1))
- **40 U.S.C. 3131 / FAR 28.102-1 / 90 FR 41872** ([Primary Source](https://www.acquisition.gov/far/28.102-1))
- **NCCI Experience Rating Plan Manual / Basic Manual** ([Primary Source](https://www.ncci.com/))
- **NCCI Basic Manual Class Codes and NCCI Experience Rating Plan Manual** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **31 CFR Part 223 U.S. Treasury Circular 570, 40 U.S.C. Section 3131, and California BPC Section 7071.6** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **40 U.S.C. Section 3131 Federal Miller Act, 48 CFR Part 28 (FAR 28.102-2), and State Little Miller Acts** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **40 U.S.C. Section 3133(b) Miller Act 90-Day Notice Rule, California Civil Code Section 8132, and Texas Property Code Chapter 53** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **31 U.S.C. Section 3903 Federal Prompt Payment Act, 48 CFR 52.232-5 Progress Payments, and State Retainage Caps** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **40 U.S.C. Section 3141 Davis-Bacon Act, 29 CFR Section 5.5 Certified Payroll WH-347, and 29 CFR Part 5** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **29 U.S.C. Section 1112 (ERISA Section 412), 29 CFR 2580.412-1, and U.S. Treasury Circular 570** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **48 CFR Part 31 (FAR Contract Cost Principles), IRC Section 460 Percentage-of-Completion, and AIA A102** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **NCCI Experience Rating Plan Rule 2-E and State Workers Compensation Rating Bureau Manuals** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **40 U.S.C. Section 3133(b) Miller Act, California Civil Code Section 8204, Texas Property Code Section 53.056, and Florida Statutes Section 713.06** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **SFAA Surety Underwriting Benchmarks and 40 U.S.C. 3131 (Miller Act)** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **40 U.S.C. Section 3131 (Miller Act) & AIA Document A312-2010 Dual-Obligee Subcontractor Surety Standards** ([Primary Source](https://www.acquisition.gov/far/28.101))
- **Texas Property Code Section 53.101 (10% Statutory Reserved Funds) & Section 53.056 (15th Day of 3rd Month Derivative Notice)** ([Primary Source](https://www.acquisition.gov/far/28.101))

## Deterministic Verification

Run the included self-test script to verify row counts, benchmark datasets, MCP round-trips, and schema validity:

```bash
python3 verify_schedules.py
```
