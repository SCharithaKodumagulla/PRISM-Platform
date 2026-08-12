# Push commands

Everything is committed locally. These are the exact commands to publish, in order.

Nothing here has been run for you — no repositories were created and nothing was pushed.

**Before you start, read [§0](#0-read-this-first). Two of these repos had their history
rewritten, and one push is irreversible.**

---

## 0. Read this first

### The NSDUH repo already has a remote and a shared history
`NSDUH-Pipeline` exists on GitHub and its history was **not** rewritten. It pushes normally.

### FAERS and PRISM histories were rewritten
Both had commits rebuilt to purge files that could not be published:

| Repo | Purged | Why |
|---|---|---|
| FAERS | `data/raw/*.zip` (1.3 GB), `pipeline/results/parsed/` (4.0 GB) | `drug.csv` is 1.8 GB — 18× GitHub's 100 MB hard per-file limit. The push would have been **rejected**, not merely warned about. |
| PRISM | `Scenarios.docx` | Real clinical case material; must not be published |

Every commit SHA in those two repos changed. Neither has ever been pushed anywhere, so
nothing downstream can break — but if you have another clone of either on any machine,
**discard it** rather than merging, or the purged blobs will be reintroduced.

### Backups
Pre-rewrite `.git` directories, outside OneDrive so they don't sync:

```
/Users/kodumags/git-backups/FAERS-git-20260810     (1.9 GB)
/Users/kodumags/git-backups/PRISM-git-20260811     (1.4 MB)
```

Keep them until you have confirmed the pushed repos look right. To inspect one without
touching the live repo:

```bash
git --git-dir=/Users/kodumags/git-backups/FAERS-git-20260810 log --oneline
```

---

## 1. Install the GitHub CLI

```bash
brew install gh
gh auth login          # choose GitHub.com -> HTTPS -> authenticate in browser
gh auth status         # confirm
```

Prefer not to install `gh`? Create each repo through the web UI as **empty** — no README,
no .gitignore, no licence — then skip the `gh repo create` lines and use only the
`git remote add` / `git push` lines.

---

## 2. Pre-flight checks

Run these before pushing anything. Each should print what's noted.

```bash
cd "/Users/kodumags/PRISM-Project"

# Phase2 (FAERS) must be small and free of bulk data
git -C Phase2 count-objects -vH | grep size-pack                       # ~2 MB, not 513 MB
git -C Phase2 log --all --diff-filter=A --name-only --pretty=format: | grep -c '\.zip$'   # 0
git -C Phase2 log --all --diff-filter=A --name-only --pretty=format: | grep -c 'results/parsed'  # 0

# Phase3 (PRISM) must not contain clinical source material
git -C Phase3 rev-list --objects --all | grep -ci 'scenarios.docx'     # 0
git -C Phase3 check-ignore private/Scenarios.docx                      # prints the path

# No repo should be pushing a file above GitHub's 100 MB limit
for d in Phase1 Phase2 Phase3; do
  echo "== $d"
  git -C "$d" ls-files | while read -r f; do
    [ -f "$d/$f" ] && s=$(stat -f%z "$d/$f") && [ "$s" -gt 52428800 ] && echo "  LARGE: $((s/1048576))MB $f"
  done
done                                                                   # prints nothing
```

---

## 3. Push Phase 1 — NSDUH

Already has `origin`. Its history is intact, so this is an ordinary push.

```bash
cd "/Users/kodumags/PRISM-Project/Phase1"
git remote -v                     # origin -> SCharithaKodumagulla/NSDUH-Pipeline
git push origin main
```

If it rejects as non-fast-forward, the remote has commits you don't: `git pull --rebase
origin main`, re-check, then push.

---

## 4. Push Phase 2 — FAERS

```bash
cd "/Users/kodumags/PRISM-Project/Phase2"

gh repo create SCharithaKodumagulla/FAERS-Pharmacovigilance \
  --public \
  --description "Drug-substance safety signal detection across 7.47M FAERS cases (2020-2024)"

git remote add origin https://github.com/SCharithaKodumagulla/FAERS-Pharmacovigilance.git
git push -u origin main
git push origin path2-faers-pipeline      # optional: the development branch
```

---

## 5. Push Phase 3 — PRISM

```bash
cd "/Users/kodumags/PRISM-Project/Phase3"

gh repo create SCharithaKodumagulla/PRISM \
  --public \
  --description "Polysubstance Risk & Interaction Surveillance for Mental-health prescribing - MCP server with a 7-level evidence cascade"

git remote add origin https://github.com/SCharithaKodumagulla/PRISM.git
git push -u origin main
git push origin path3-cascade-integration path3-phase2    # optional
```

**Immediately after this push**, confirm the clinical document is absent:

```bash
gh api repos/SCharithaKodumagulla/PRISM/git/trees/main?recursive=1 \
  --jq '.tree[].path' | grep -i scenarios
```

Expect only `scenarios/README.md` and `scenarios/scenarios_synthetic.json`. If
`Scenarios.docx` appears, **delete the repository immediately** (`gh repo delete`) — a
force-push does not remove blobs already reachable through GitHub's API cache.

---

## 6. Push the umbrella and wire up submodules

Submodules can only be added once the three repos exist, which is why this step is last.

```bash
cd "/Users/kodumags/PRISM-Project"

gh repo create SCharithaKodumagulla/PRISM-Platform \
  --public \
  --description "Population epidemiology -> pharmacovigilance -> LLM clinical reasoning. Umbrella for the three-phase PRISM platform."

git remote add origin https://github.com/SCharithaKodumagulla/PRISM-Platform.git

# Submodule paths must be Phase1/Phase2/Phase3 - Phase 3 resolves its inputs by those
# names (src/db/import_path3_data.py), so a clone using the repo names would not find them.
git submodule add https://github.com/SCharithaKodumagulla/NSDUH-Pipeline.git Phase1
git submodule add https://github.com/SCharithaKodumagulla/FAERS-Pharmacovigilance.git Phase2
git submodule add https://github.com/SCharithaKodumagulla/PRISM.git Phase3

git add .gitmodules Phase1 Phase2 Phase3
git commit -m "Add the three phase repositories as submodules"
git push -u origin main
```

Note: `Phase1/`, `Phase2/` and `Phase3/` are currently listed in `.gitignore` so the
umbrella does not try to track them as plain directories before they are submodules. Remove
those three lines just before running `git submodule add`.

---

## 7. Verify

```bash
cd /tmp && rm -rf prism-verify && mkdir prism-verify && cd prism-verify
git clone --recurse-submodules https://github.com/SCharithaKodumagulla/PRISM-Platform.git
cd PRISM-Platform

du -sh .                                  # tens of MB, NOT gigabytes
ls NSDUH-Pipeline FAERS-Pharmacovigilance PRISM
find . -name "Scenarios.docx"             # nothing
find . -name "*.zip" -size +10M           # nothing
```

Then confirm Phase 3 rebuilds from a clean clone:

```bash
cd PRISM
python -m venv venv && ./venv/bin/pip install -r requirements.txt
createdb prism_verify
psql prism_verify -f src/db/schema.sql -f src/db/migrations_path3.sql
DATABASE_URL=postgresql://localhost/prism_verify ./venv/bin/python -m src.db.seed --reference-only
DATABASE_URL=postgresql://localhost/prism_verify ./venv/bin/python -m src.db.load_scenarios --replace
NSDUH_RESULTS=../NSDUH-Pipeline/corrected/results \
FAERS_RESULTS=../FAERS-Pharmacovigilance/pipeline/results \
DATABASE_URL=postgresql://localhost/prism_verify ./venv/bin/python src/db/import_path3_data.py
```

Expected: `nsduh_risk_profiles: 1,188`, `nsduh_annual_trends: 60`, `faers_signals: 47,103`.

---

## 8. Afterwards

- Add repository topics on GitHub for discoverability: `pharmacovigilance`,
  `model-context-protocol`, `nsduh`, `faers`, `clinical-decision-support`.
- Enable branch protection on `main` once CI has run green at least once.
- Mint a Zenodo DOI per repo at manuscript submission, and add the DOI badge to each README
  and the `doi:` field in each `CITATION.cff`.
- Delete `/Users/kodumags/git-backups/` once you're satisfied — it holds 1.9 GB.
