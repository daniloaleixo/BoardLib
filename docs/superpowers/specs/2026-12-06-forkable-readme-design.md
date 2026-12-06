# Forkable README design

## Intent

Make this fork usable by technically comfortable climbers. They fork the repo,
point it at their own Kilter account, and get the same analysis charts. The
README sells the project with real screenshots, explains what it does and why
Kilter needs special handling, and walks through setup end to end.

## Goals, non-goals, anti-goals

- Goal: a stranger can go from fork to rendered notebook using only the README.
- Goal: same visual style as the NeuroEvolutionMarketTrader README (centred
  header, badges, at-a-glance stats, mermaid diagrams, Buy Me a Coffee).
- Non-goal: a hosted web app, or support for non-technical users.
- Non-goal: changes to analysis logic or to the sync tools.
- Anti-goal: redistributing Aurora's climb catalogue (`kilter.sqlite3`).

## Approaches considered

- A. Attach `kilter.sqlite3` to a GitHub Release. Smoothest, but republishes
  Aurora data. Rejected.
- B. Users fetch the catalogue themselves. **Chosen.** Verified 2026-12-06:
  `boardlib database kilter kilter.sqlite3` (no `-u`) downloads the last
  Aurora-era app (3.9.18) from apkpure in ~13 s and yields a catalogue
  identical to the maintainer's (344,504 climbs, 39 grades). The README warns
  this depends on apkpure keeping that version.

## Design

README sections, in order:

1. Centred header, tagline, badges (Python, Jupyter, Kilter, license, Buy Me a Coffee).
2. At a glance: stats computed from the maintainer's `output`.
3. How it works: mermaid flow from Keycloak login and PowerSync `logs`, joined
   with the catalogue, to the CSV and notebook.
4. Gallery: chart PNGs extracted from `analysis.ipynb` into `docs/images/`.
5. Quickstart: fork/clone, venv + `pip install -e ".[analysis]"`, `.env` with
   `KILTER_USERNAME`/`KILTER_PASSWORD`, catalogue download, `tools/kilter_logbook.py`,
   run the notebook.
6. Why Kilter is special: Aurora shutdown in March 2026, new stack.
7. Make it yours: editing the scoring table and charts.
8. Limitations: post-split climbs show as unknown, no comment/mirror data,
   Tension and Moonboard untested with the notebook.
9. Original `boardlib` CLI docs, credited to lemeryfertitta/BoardLib.
10. Support (Buy Me a Coffee button) and license.

Other changes:

- `.github/FUNDING.yml` with `buy_me_a_coffee: daniloaleixo`.
- Notebook: neutral intro text; a comment marking the scoring table as the
  user's to tune. No logic changes.
- Delivered on branch `docs/forkable-readme` as a PR; the maintainer merges.

## Left to the builder

Exact copy, badge set, which stats go in "at a glance", image file names.
