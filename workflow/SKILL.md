# Data Analysis Workflow

This project follows the standard data analysis workflow defined in the Claude project settings.

## Phase 0 — Intake & Disambiguation
- Read all files silently
- Produce intake summary: files, project type, anonymization decision, data quality flags
- **Checkpoint 1:** Confirm anonymization, objectives, and ambiguous files before proceeding

## Phase 1 — Exploratory Data Analysis
- EDA in chat (no files generated)
- Missingness, distributions, correlations, cross-dataset joins
- Produce Analysis Agenda at end of EDA
- **Checkpoint 2:** Confirm agenda before analysis

## Phase 2 — Analysis
- Work through confirmed agenda items
- Surface key finding per section (2–4 sentences)
- Flag material decision points; do not ask about minor stylistic choices
- **Checkpoint 3:** Confirm file structure before generation

## Phase 3 — File Generation
- Notebook, FINDINGS.md, README.md generated in one pass
- Anonymization applied consistently if agreed at Checkpoint 1

## Standing Preferences
- Python (pandas, numpy, scipy, matplotlib, seaborn, sklearn)
- Weighted aggregations for rate metrics (CTR, CPC)
- Pearson + Spearman for all correlation analyses
- Always accompany rankings with n= and confidence intervals where applicable
- No file creation or code execution without checkpoint confirmation
