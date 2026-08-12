# PRISM Platform

Clinical decision support checks **drug–drug** interactions. It largely ignores
**drug–substance** and **substance–substance** risk — which is where overdose mortality
actually comes from (opioid + benzodiazepine, opioid + alcohol).

This platform closes that gap in three phases: establish who is at risk at population
scale, find what has actually harmed people in the real world, then fuse both into a
reasoning layer an LLM can call safely.

```
Phase 1  NSDUH        population epidemiology      who is at risk, and is that changing?
   │                  n = 265,334, design-correct complex-survey estimates
   ├─ nsduh_model_coefficients.json, risk_profiles, annual_trends
   ▼
Phase 3  PRISM  ◄──── 7-level evidence cascade, 47 MCP tools, 29-table prism_db
   ▲
   ├─ faers_drug_substance_signals.csv  (cascade Level 6)
   │
Phase 2  FAERS        pharmacovigilance            what has actually harmed people?
                      7.47M unique cases, 47,103 ROR signals
```

## Repositories

| Phase | Repository | What it is |
|---|---|---|
| 1 | [NSDUH-Pipeline](https://github.com/SCharithaKodumagulla/NSDUH-Pipeline) | Survey-weighted analysis of substance use × mental illness, NSDUH 2020–2024 |
| 2 | [FAERS-Pharmacovigilance](https://github.com/SCharithaKodumagulla/FAERS-Pharmacovigilance) | Drug–substance signal detection across 20 FAERS quarters |
| 3 | [PRISM](https://github.com/SCharithaKodumagulla/PRISM) | MCP server, 7-level cascade, FastAPI bridge, Next.js app |

Clone everything:

```bash
git clone --recurse-submodules https://github.com/SCharithaKodumagulla/PRISM-Platform
```

## Documentation

| Document | Covers |
|---|---|
| [`DATA_CONTRACTS.md`](DATA_CONTRACTS.md) | The five files connecting the phases — schemas and stability rules |
| [`docs/00_ARCHITECTURE_AND_MCP.md`](docs/00_ARCHITECTURE_AND_MCP.md) | System architecture, what MCP is, a request end to end |
| [`docs/01_PHASE1_NSDUH.md`](docs/01_PHASE1_NSDUH.md) | Phase 1 methods and results |
| [`docs/02_PHASE2_FAERS.md`](docs/02_PHASE2_FAERS.md) | Phase 2 methods and results |
| [`docs/03_PHASE3_MCP_CASCADE.md`](docs/03_PHASE3_MCP_CASCADE.md) | The cascade and the MCP tool surface |
| [`docs/04_CASCADE_LEVELS_LITERATURE.md`](docs/04_CASCADE_LEVELS_LITERATURE.md) | Each cascade level's method and citations |
| [`docs/05_DUAL_USE_PLATFORM.md`](docs/05_DUAL_USE_PLATFORM.md) | Patient vs. physician experience |

## Publication programme

| Paper | Phase | Claim | Status |
|---|---|---|---|
| 1 | NSDUH | Prevalence shifted 2020–2024; the substance → mental-illness association did **not** (0/21 year interactions survive FDR) | analysis complete |
| 2 | NSDUH × FAERS | FAERS systematically under-captures substance co-use; NSDUH bounds by how much, and correcting for it re-ranks drug–substance signals | in progress |
| 3 | PRISM | An evidence cascade lets an LLM do interaction assessment without hallucinating one | system built and validated |

Phase 1's 2025 extension is blocked on data availability: SAMHSA released the 2025 NSDUH
results on 2026-07-27, but the public use file, codebook, and Data Users' Guide are still
listed "Coming Soon." SAMHSA also states that 2025 data **must not** be combined with 2020
or earlier, which is why 2021–2024 is the primary analytic frame and 2020 is a sensitivity
analysis.

## Reproducing end to end

```bash
git clone --recurse-submodules https://github.com/SCharithaKodumagulla/PRISM-Platform
cd PRISM-Platform

# Phase 2 inputs (~1.3 GB from FDA; NSDUH files must be fetched from SAMHSA by hand)
FAERS-Pharmacovigilance/scripts/download_faers.sh
FAERS-Pharmacovigilance/scripts/verify_manifest.sh

# Phase 3
cd PRISM
python -m venv venv && ./venv/bin/pip install -r requirements.txt
createdb prism_db
psql prism_db -f src/db/schema.sql -f src/db/migrations_path3.sql
./venv/bin/python -m src.db.seed --reference-only
./venv/bin/python -m src.db.load_scenarios --replace
./venv/bin/python src/db/import_path3_data.py
PRISM_OFFLINE=1 ./venv/bin/python validate_scenarios.py
```

Set `PRISM_OFFLINE=1` for reproducible runs: without it, whether cascade Level 2 (OpenFDA)
fires depends on network availability at run time.

## Status and caveats

- **Not a medical device.** Research artifact only; not reviewed by any regulatory
  authority; must not direct patient care. The cascade surfaces evidence with provenance and
  never issues directives — the validation harness checks this.
- Real clinical scenarios are not distributed. Public repos ship a synthetic 14-case set
  that reproduces identical severities.
- Phase 2's substance detector was corrected in August 2026; alcohol case counts fell 53%
  and one published signal was withdrawn. See that repo's README.

## License

MIT (code). NSDUH and FAERS data are public-domain U.S. federal works, obtained from SAMHSA
and FDA respectively and not redistributed here.
