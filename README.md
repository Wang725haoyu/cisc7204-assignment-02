# CISC7204 Assignment 02 — Data Visualization with Python & Pair Project

**Student:** Haoyu Wang (WANG HAOYU), MC654262
**Course:** CISC7204 Data Science and Data Visualization, Class E
**Term:** 2026/01

## Part 1 — Module 01–05 Data Visualization Labs (individual)

`module_notebooks/` contains my completed notebooks covering Python data visualization across five modules — `matplotlib`, `seaborn`, `bokeh`, and interactive plotting.

| Module | Notebooks |
|---|---|
| 01 | Lab01, Lab02 |
| 02 | Lab01, Lab02, Lab03 |
| 03 | Lab01, Lab02 |
| 04 | Lab01 |
| 05 | PracticeProjLab01, FinalProjLab01 |

## Part 2 — Pair 11 Project: Information Audit of Rua da Cinco de Outubro, Macau

`pair11_project/` is the final deliverable of the Pair 11 project — an evidence-based audit of 14 shops on Macau's Rua da Cinco de Outubro, triangulating DSEDT, MGTO and consumer-registry data sources.

- `CISC7204_Assignment02_Pair11_Analysis.ipynb` — full analysis notebook (all cells executed, 0 errors, figures embedded)
- `reproduce_analysis.py` — regenerates all figures and `analysis_summary.json` from raw data (runs headless with the `Agg` backend)
- `data/` — source CSVs (DSEDT, MGTO, consumer registry, IAM, category theme, branch matching, shops analysis)
- `figures/` — 3 publication figures at 300 dpi
- `manifest_sha256.json` — integrity manifest with cross-platform (posix) paths
- `requirements.txt` — `matplotlib==3.11.2`
- `analysis_summary.json` — key results (History 8/14, Craft transmission 7/14, Innovation 4/14)
- `CISC7204-Assgn02-Pair11-RevisedProjectProposal.docx` — revised project proposal

## Reproducing the pair project

```bash
cd pair11_project
pip install -r requirements.txt
python reproduce_analysis.py
# -> writes analysis_summary.json and figures/*.png
```

Expected output matches `analysis_summary.json`: History theme 8/14, Craft transmission 7/14, Innovation 4/14.

## Collaboration

Pair 11: **Haoyu Wang (MC654262)** and **MC65390**. This repository is hosted under Haoyu Wang's GitHub account with the teammate's consent; both contributors are credited in the proposal's Collaboration section.

## Note

Coursework submitted for CISC7204 Assignment 02. No passwords, API keys, personal data, or restricted datasets are exposed.
