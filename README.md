---
license: cc-by-4.0
task_categories:
  - tabular-regression
  - time-series-forecasting
tags:
  - finance
  - auto-abs
  - credit-risk
  - sec-edgar
  - abs-ee
  - delinquency
  - loss-severity
  - consumer-credit
pretty_name: U.S. Auto ABS Public Credit Benchmarks (SEC Form ABS-EE)
size_categories:
  - n<1K
---

# U.S. Auto ABS Public Credit Benchmarks (SEC Form ABS-EE)

Clean, normalized aggregate benchmarks for U.S. public auto loan asset-backed securities (ABS), built from **SEC Form ABS-EE (Schedule AL)** monthly loan-level filings across **20 tracked issuer families** (captive finance arms, banks, and subprime auto lenders).

Published and maintained by **[LoanTape](https://loantapedata.com)** — live dashboards, issuer drill-downs, and full loan-level exports (42M+ securitized auto assets since 2016) are available at [loantapedata.com/auto-abs-performance/](https://loantapedata.com/auto-abs-performance/) and [loantapedata.com/abs-ee-data/](https://loantapedata.com/abs-ee-data/).

> **Data coverage & release cutoff:** Complete 20-issuer release through **September 2026 (`2026-09`)** (`7.49M` active auto loans, `$143.49B` active ending balance; loans only, leases excluded). Prime = origination FICO `660+`; Subprime = origination FICO `300–659`; Unscored = no valid consumer credit score.

---

## Files Included

| File | Grain & Coverage | Key Columns |
|---|---|---|
| `monthly_prime_subprime_delinquency.csv` | **2017-01 through 2026-09** (117 months × 4 credit segments: `All`, `Prime`, `Subprime`, `Unscored`) | `report_month`, `credit_segment`, `issuer_count`, `active_loans`, `active_balance_usd`, `dq30_rate_pct`, `dq60_rate_pct` |
| `state_auto_delinquency_202609.csv` | **All 50 U.S. states + DC** (September 2026 complete 20-issuer snapshot) | `state`, `active_loans`, `active_balance_usd`, `all_dq30_rate_pct`, `subprime_balance_share_pct`, `subprime_dq30_rate_pct`, `subprime_dq60_rate_pct`, `prime_dq30_rate_pct`, `subprime_dq30_yoy_pp` |
| `quarterly_vintage_ltl_202609.csv` | **2017 Q1 – 2025 Q2** × `Prime`/`Subprime` × `MOB 12, 18, 24, 30, 36, 42, 48` (fully seasoned cohorts only; excludes gross-only Mercedes-Benz) | `credit_segment`, `vintage_quarter`, `mob`, `loan_count`, `original_balance_usd`, `cum_gross_loss_pct`, `cum_net_loss_pct`, `loss_to_liquidation_pct`, `governed_recovery_rate_pct`, `ever_60_dpd_pct` |
| `sec_schedule_al_field_dictionary.csv` | **All 72 official SEC ABS v3.1 Schedule AL auto-loan XML elements** + 4 common non-official search aliases | `field_name`, `category`, `schema_status`, `description`, `loantape_normalization_note` |

---

## Headline Readings (September 2026, Complete 20-Issuer Release)

- **All auto loans 30+ DPD:** `6.35%` (`2.44%` 60+ DPD) across `7,486,459` active loans (`$143.49B`)
- **Prime (`660+` FICO) 30+ DPD:** `1.67%` (`0.55%` 60+ DPD) across `5,187,691` active loans (`$98.38B`)
- **Subprime (`<660` FICO) 30+ DPD:** `17.70%` (`7.00%` 60+ DPD) across `2,070,133` active loans (`$40.41B`)
- **State 30+ DPD range (`$200M+` states):** `9.57%` in Mississippi to `2.88%` in Minnesota (`3.3x` spread; subprime share explains `88%` of variance)
- **Peak Subprime quarterly Loss-to-Liquidation (MOB 36):** `16.59%` (`2022 Q2` cohort; `10.83%` CNL, `38.95%` governed recovery) on LoanTape's governed first-charge-off exposure basis (excluding Mercedes-Benz)

---

## Quickstart (DuckDB & pandas)

```python
import pandas as pd

monthly = pd.read_csv("monthly_prime_subprime_delinquency.csv")
print(monthly[monthly["report_month"] == "2026-09"])

states = pd.read_csv("state_auto_delinquency_202609.csv")
print(states.head(10)[["state", "all_dq30_rate_pct", "subprime_balance_share_pct", "subprime_dq30_rate_pct"]])
```

```sql
-- DuckDB direct query
SELECT report_month, credit_segment, dq30_rate_pct, dq60_rate_pct
FROM read_csv_auto('monthly_prime_subprime_delinquency.csv')
WHERE report_month >= '2025-01' AND credit_segment IN ('Prime', 'Subprime')
ORDER BY report_month, credit_segment;
```

---

## Methodology & Definitions

1. **Population:** Public Regulation AB-II auto loan securitizations filed on SEC Form ABS-EE across 20 active issuer families (Ally, BMW, Bridgecrest, Capital One, CarMax, Carvana, Drive, Exeter, Fifth Third, Ford Motor Credit, GM Financial, Harley-Davidson, Honda, Hyundai, Mercedes-Benz, Nissan, Santander, Toyota, Volkswagen, World Omni). Auto leases are excluded.
2. **Delinquency:** Balance-weighted `30+` and `60+` days past due ending balances (`currentDelinquencyStatus` on `reportingPeriodActualEndBalanceAmount`) divided by active ending principal balance.
3. **Governed Loss-to-Liquidation & Recoveries:** Computed on LoanTape's prefix-stable first-charge-off exposure basis (`cum_net_loss / cum_principal_reduction`; recovery = `(cum_gross_loss - cum_net_loss) / cum_gross_loss`), requiring full MOB seasoning (`quarter_age >= mob + 1`) and excluding Mercedes-Benz (whose ABS-EE filings omit loan-level recovery rows).
4. **Source Attribution & License:** Licensed under **CC-BY-4.0**. When citing these benchmarks in research, news coverage, or notebooks, please attribute **LoanTape (https://loantapedata.com)** and link to [https://loantapedata.com/auto-abs-performance/](https://loantapedata.com/auto-abs-performance/). Original SEC filings remain the authoritative public source; informational only, not investment advice.

---

## Full Loan-Level Data & Research

- **Live Auto ABS Performance Tracker:** [https://loantapedata.com/auto-abs-performance/](https://loantapedata.com/auto-abs-performance/)
- **SEC Form ABS-EE Schema & Coverage:** [https://loantapedata.com/abs-ee-data/](https://loantapedata.com/abs-ee-data/)
- **Research Blog & Data Deep Dives:** [https://loantapedata.com/blog](https://loantapedata.com/blog)
- **Plans & Full Loan-Level Exports:** [https://loantapedata.com/pricing](https://loantapedata.com/pricing)
