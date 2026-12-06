# Forkable README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A README that lets a technically comfortable Kilter climber fork this repo and reproduce the analysis on their own logbook.

**Architecture:** Documentation only. Chart PNGs are extracted from the saved outputs of `analysis.ipynb`. Stats come from the gitignored `output` CSV. The notebook gets text-only edits. No library or tool code changes.

**Tech Stack:** Markdown (GitHub-flavoured, mermaid), Jupyter notebook JSON, Python 3 stdlib for extraction.

**Spec:** `docs/superpowers/specs/2026-12-06-forkable-readme-design.md`

## Global Constraints

- Do not redistribute `kilter.sqlite3`. Users fetch it with `boardlib database kilter kilter.sqlite3` (no `-u`).
- Buy Me a Coffee handle: `daniloaleixo` → `https://buymeacoffee.com/daniloaleixo`.
- Upstream credit: `lemeryfertitta/BoardLib`.
- No logic changes to `analysis.ipynb`, `src/`, or `tools/`.
- Never print or commit `.env` values. `output` and `*.sqlite3` stay gitignored.
- Commit subjects: short imperative sentence case (repo convention), ending with the `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` trailer.
- Work on branch `docs/forkable-readme`; deliver as a PR, do not merge.

## Review Focus

1. A newcomer with no `kilter.sqlite3` runs the logbook step first: the README must order catalogue download before sync, and say what happens without it (unknown climbs, no grades).
2. A password containing spaces or quotes: the `.env` instructions must show how values are passed (`sed -n 's/^KEY=//p' .env`), not `source .env`.
3. Wrong credentials: the README must say Keycloak gives one error for wrong email or wrong password, and warn that repeated tries risk a lockout.
4. Python 3.8: the README must state 3.9+ even though `pyproject.toml` says 3.8.
5. Every image and relative link in the README resolves to a file in the repo (checked in Task 3, Step 3).

---

### Task 1: Extract chart screenshots

**Files:**
- Create: `docs/images/*.png`

**Interfaces:**
- Produces: PNGs named `NN-<slug>.png` where `NN` is the notebook cell index, e.g. `09-sessions.png`, `11-grade-progression.png`, `13-send-rate.png`, `15-tries.png`, `17-top-routes.png`, `19-benchmarks-a.png`, `19-benchmarks-b.png`, `21-angles.png`, `23-monthly-points.png`. Task 3 links to these exact names.

- [ ] **Step 1:** Write a throwaway script in the scratchpad (not the repo) that loads `analysis.ipynb` with `json`, and for each code cell base64-decodes every `outputs[*].data["image/png"]` into `docs/images/` using the names above.
- [ ] **Step 2:** Verify: `ls docs/images/*.png | wc -l` prints `10` (cell 19 has two images). Open two of them with the Read tool and confirm they are the charts named.
- [ ] **Step 3:** Commit `docs/images/` — "Add notebook chart screenshots".

### Task 2: Neutralise notebook text

**Files:**
- Modify: `analysis.ipynb` cells 0, 22, 23 (source only; leave outputs and execution counts untouched)

- [ ] **Step 1:** Cell 0 second line becomes: `Exploring climbing progression on the Kilter board, from the first logged session to the latest. Reads the \`output\` CSV in the repo root.`
- [ ] **Step 2:** Cell 22: add the missing row `| 6c+ | 75 |` at the top of the table, and append the line `These values are the author's. Edit \`FONT_GRADE_POINTS\` in the next cell to suit your own grade range.`
- [ ] **Step 3:** Cell 23: insert as first line `# Tune these to your own grade range; grades not listed score 0.`
- [ ] **Step 4:** Edit via a scratchpad Python script that modifies only `cells[i]["source"]` and writes back with `json.dump(nb, f, indent=1, ensure_ascii=False)` plus trailing newline. Verify: `git diff --stat analysis.ipynb` shows only a handful of changed lines (under 15), and `.venv/bin/python -c "import json; json.load(open('analysis.ipynb'))"` succeeds.
- [ ] **Step 5:** Commit — "Make notebook intro and scoring text generic".

### Task 3: README and funding

**Files:**
- Modify: `README.md` (full rewrite)
- Create: `.github/FUNDING.yml` containing `buy_me_a_coffee: daniloaleixo`

**Interfaces:**
- Consumes: image names from Task 1.

- [ ] **Step 1:** Compute the "at a glance" numbers from `output` with pandas: total logged climbs, ascents, sessions (distinct dates), hardest Font grade sent, date span in months. Use those values verbatim in the README.
- [ ] **Step 2:** Write `README.md` with the ten sections from the spec, in order. Required content:
  - Header: title `🧗 Kilter Logbook Analysis`, a one-line tagline, badges (Python 3.9+, Jupyter, Kilter Board, MIT license → `LICENSE`, Buy Me a Coffee), and an anchor nav row.
  - At a glance: 4-cell table from Step 1.
  - How it works: mermaid `flowchart LR` — Keycloak (`idp.kiltergrips.com`) → PowerSync `logs` → join with `kilter.sqlite3` (names + grades) → `output` CSV → `analysis.ipynb`.
  - Gallery: all 10 images, two per row in an HTML table, each with a one-line caption.
  - Quickstart, numbered: fork/clone; `python3 -m venv .venv && .venv/bin/pip install -e ".[analysis]"` (Python 3.9+); create `.env` with `KILTER_USERNAME=<email>` and `KILTER_PASSWORD=...`; `.venv/bin/boardlib database kilter kilter.sqlite3` (~190 MB, no `-u`); the exact `tools/kilter_logbook.py` invocation (read its argparse; pass creds with the `sed` form from Review Focus 2); `.venv/bin/jupyter notebook analysis.ipynb` and Run All.
  - Why Kilter is special: Aurora shutdown March 2026, new Keycloak + PowerSync stack, catalogue reused because UUIDs and the 39 grade IDs carried over; apkpure dependency warning.
  - Make it yours: scoring table (`FONT_GRADE_POINTS`, `GRADE_COLORS`), adding charts.
  - Limitations: post-split climbs export as `(unknown climb <prefix>)`; `comment` empty and `is_mirror` always False; Keycloak error ambiguity and lockout risk; Tension/Moonboard use the original CLI and are untested with the notebook.
  - Original BoardLib CLI: the current README's database/logbook/images sections, condensed, credited and linked to upstream.
  - Support: the official yellow Buy Me a Coffee button image linking to the handle; License: MIT.
- [ ] **Step 3:** Verify links: a scratchpad script extracts every `](path)` and `src="path"` that is not `http`/`#`, and asserts each exists on disk. Expected: no missing paths. Grep the README for `@` email patterns and for any `.env` value: none.
- [ ] **Step 4:** Commit — "Rewrite README for people forking the repo".

### Task 4: Ship

- [ ] **Step 1:** `python -m unittest discover` — expected 25 tests, 1 error (`test_logbook_entries`, pre-existing). `ruff check .` — clean.
- [ ] **Step 2:** `git push -u origin docs/forkable-readme`, then `gh pr create` with a body summarising the change and ending with `🤖 Generated with [Claude Code](https://claude.com/claude-code)`.
- [ ] **Step 3:** Report the PR URL and ask the user to check the rendered README in the PR (mermaid and images).
