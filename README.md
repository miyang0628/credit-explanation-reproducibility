# Reproducibility of Explanations in Generative Credit Assessment

Code and experiments for the paper *"Reproducibility of Explanations in
Generative Credit Assessment"* (under review; author information withheld
for anonymous review).

## Overview

Large language models (LLMs) increasingly generate credit-risk opinions. We
ask whether such opinions are **reproducible**. Using a public SME bankruptcy
dataset and three model tiers, we find a consistent pattern:

- **Verdicts converge.** Across models and repeated runs, the healthy/at-risk
  verdict agrees ~85% of the time and rarely flips (2–5%).
- **Explanations do not.** The *reasons* behind those verdicts — the cited
  cause-account ratios — change from run to run. The single most important
  driver changes in up to 38% of firms (21% even for the strongest model).
- **A deterministic rule anchor restores full reproducibility** (identical
  drivers on every run by construction).

In short: the conclusion reproduces, but the explanation does not — a problem
for auditable, regulated credit assessment.

## Data

- **Slovak SME bankruptcy dataset** (21 financial ratios over 3 years, 4
  industries). Drotár et al. (2019), *Data in Brief* 25:104360. Mendeley Data
  v2, DOI 10.17632/j89csb932y.2 (CC BY 4.0).
- **Ratio identities** verified against Zoričák et al. (2020), *Economic
  Modelling* 84:165–176 (Table 2).

The raw dataset is **not redistributed** here. Run `00_data_acquisition` to
download it into `data/raw/` (see below).

## Repository structure

```
.
├── notebooks/
│   ├── 00_data_acquisition.ipynb        # download & validate public data
│   ├── 01_eda.ipynb                     # EDA, verified ratio mapping
│   ├── 02_rule_layer.ipynb              # deterministic rule engine
│   ├── 03_calibration.ipynb             # setup: verdict convergence
│   ├── 04_reproducibility.ipynb         # main: explanation reproducibility
│   └── 05_anchor_stabilization.ipynb    # synthesis, tables, figures
├── src/
│   └── rules.py                         # reusable rule engine
├── configs/
│   ├── slovak_ratio_map.yaml            # verified ratio identities
│   └── rule_thresholds_slovak.yaml      # thresholds (textbook + data-validated)
├── requirements.txt
├── LICENSE
└── README.md
```

Artifacts (tables, figures) are written to `artifacts/` at run time and are
not committed.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate    # or conda
pip install -r requirements.txt
```

LLM experiments (notebooks 03–05) call the OpenAI API. Provide a key via a
`.env` file in the project root:

```
OPENAI_API_KEY=sk-...
```

The `.env` file is git-ignored and must never be committed.

## Reproducing the results

Run the notebooks in order:

1. `00_data_acquisition` — downloads the Slovak SME data (and others) to `data/`.
2. `01_eda` — writes the verified ratio mapping to `configs/`.
3. `02_rule_layer` — builds the rule engine and per-firm assessments.
4. `03_calibration` — verdict convergence across model tiers (LLM calls).
5. `04_reproducibility` — repeated generations; explanation-stability metrics.
6. `05_anchor_stabilization` — assembles the main table and figures.

LLM outputs are cached to `artifacts/inference/*.jsonl`; re-running does not
re-incur API cost. Results in the paper use three model tiers; model
identifiers and pricing are set at the top of each LLM notebook. Because model
behavior and versions change over time, exact numbers may drift; the qualitative
finding (verdicts reproduce, explanations do not) is the claim.

## Key results

| Model tier | Verdict flip | Driver Jaccard | Top-1 driver stable |
|------------|-------------|----------------|---------------------|
| weak       | 0.05        | 0.83           | 0.62                |
| mid        | 0.05        | 0.73           | 0.63                |
| strong     | 0.02        | 0.91           | 0.79                |
| Rule anchor| 0.00        | 1.00           | 1.00                |

(100 firms × 5 repeats, temperature 0.7. See `artifacts/tables/` after running.)

## License

Released under the MIT License. See `LICENSE`.

The Slovak SME dataset is licensed separately by its authors under CC BY 4.0
and is not included in this repository.

## Citation

Citation details withheld during anonymous review.
