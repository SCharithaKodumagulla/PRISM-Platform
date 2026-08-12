# Cross-phase data contracts

The three phases are separate repositories connected by exactly **five files**. These are
the only coupling points. Renaming a column in an upstream repo silently breaks Phase 3, so
they are pinned here.

```
NSDUH-Pipeline/corrected/results/ ──┐
                                    ├──> PRISM/src/db/import_path3_data.py ──> prism_db
FAERS-Pharmacovigilance/pipeline/results/ ─┘
```

Resolution order used by `import_path3_data.py`:

1. `NSDUH_RESULTS` / `FAERS_RESULTS` environment variables, if set
2. sibling checkouts (`../NSDUH/`, `../FAERS/`)
3. umbrella submodule layout (`../NSDUH-Pipeline/`, `../FAERS-Pharmacovigilance/`)

It fails loudly, naming every path it tried, rather than importing nothing.

---

## Phase 1 → Phase 3

### `nsduh_risk_profiles.csv` → table `nsduh_risk_profiles`
396 rows. One row per demographic profile; the importer expands it to 1,188 rows, one per
outcome.

| column | type | notes |
|---|---|---|
| `profile` | text | human-readable profile label |
| `age_CATAG7` | int | NSDUH 7-level age recode |
| `age_band` | text | e.g. `18-25` |
| `sex` | text | |
| `race` | text | |
| `poverty` | text | |
| `pred_AMI` | float | predicted probability, 0–1 |
| `pred_SMI` | float | |
| `pred_MDE` | float | |

Consumed by: `get_nsduh_risk_profile`, `get_high_risk_populations`.

### `nsduh_annual_trends.csv` → table `nsduh_annual_trends`
60 rows. Design-based prevalence with linearized CIs.

| column | type | notes |
|---|---|---|
| `year` | int | |
| `variable` | text | NSDUH variable name, e.g. `MRJYR` |
| `prevalence_pct` | float | |
| `ci_lo_pct`, `ci_hi_pct` | float | design-based, **not** naive binomial |
| `weighted_n` | float | population estimate |

Consumed by: `compare_to_national_trends`.

### `nsduh_model_coefficients.json` → `system_config['nsduh_model_coefficients']`
Logistic coefficients for real-time scoring. Top-level keys: `AMI`, `SMI`, `MDE`. Each:

```json
{
  "outcome": "AMI",
  "intercept": -1.037,
  "design_df": 100,
  "n": 213653,
  "substances": { "MRJYR": 0.745, "ALCYR": 0.034, "COCYR": 0.309, ... },
  "...": "reference-coded demographic terms"
}
```

Reference-coded: a term absent from the payload is at its reference level and contributes 0.
`design_df = #PSU − #strata = 100`; use it for t-based intervals, not the normal
approximation.

---

## Phase 2 → Phase 3

### `faers_drug_substance_signals.csv` → table `faers_signals`
100,650 rows — **every** drug–event combination with n ≥ 3, not only the 47,103 that meet
the signal rule. Filter on `signal_ror` rather than assuming the file is pre-filtered.

| column | type | notes |
|---|---|---|
| `drug`, `event` | text | `event` is a MedDRA PT |
| `a` | int | co-occurrence count |
| `expected` | float | |
| `ror`, `ror_lo`, `ror_hi` | float | |
| `prr`, `chi2` | float | |
| `ic`, `ic025` | float | BCPNN, shrunk |
| `ebgm`, `eb05` | float | empirical-Bayes Gamma-Poisson |
| `signal_ror`, `signal_ic`, `signal_eb` | bool | per-method signal flags |
| `methods_agree` | int | 0–3, how many methods concur |
| `evidence_level` | text | `A_strong_multimethod`, `C_ROR_n>=3`, `D_weak` |

Consumed by: cascade **Level 6**, `query_faers_signals`, `run_disproportionality`,
`compare_signal_to_label`.

Decimal columns are clipped on import to fit the target `DECIMAL` precision — RORs run to
five figures for rare events (valproate → foetal anticonvulsant syndrome, ROR ≈ 9,160).

### `faers_temporal_trends.csv`
Per-year ROR for each drug–event pair: `drug, event, year, a, ror`.

---

## Stability rules

1. **Adding** a column is safe. **Renaming or removing** one is a breaking change to Phase 3.
2. Both upstream repos have a CI step asserting these files exist and are non-empty.
3. `faers_drug_substance_signals.csv` and `faers_temporal_trends.csv` do **not** depend on
   substance detection, so the August 2026 detector correction left them byte-identical and
   required no `prism_db` reload. Substance-stratified outputs are *not* part of this
   contract precisely because they are the volatile surface.
4. Re-import is idempotent: every target table is truncated before load.
