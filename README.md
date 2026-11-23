# Chetanya Malhotra (`chetanyamalhotra-jpg`)

MBBS graduate working in healthcare AI, focused on **measurement and evaluation tooling for medical AI**.

## Featured work

### [medeval-lab](https://github.com/chetanyamalhotra-jpg/medeval-lab) ([v0.6.0](https://github.com/chetanyamalhotra-jpg/medeval-lab/releases/tag/v0.6.0))
An independent, local-first **Medical AI Papers & Models Evaluation Harness** for auditing medical benchmark items, running structured multi-model / multi-judge evaluations, and reporting reliability statistics honestly.

- **Paper Packs & Presets:** Versioned `paper.yaml` protocol schema with 3 synthetic starter templates and 5 built-in presets (`healthbench-rubric`, `medcalc-bench`, `medhallu-detect`, `medxpertqa-text`, `medsafety-bench`) — no upstream datasets redistributed.
- **Matrix Runner & Offline Re-Grade:** Evaluates `1 Paper Pack × N target models × M graders/judges` with separate target/evaluator roles, content-addressed caching, stop/resume, hard spend/call caps, and zero-target-call offline re-grading.
- **Reliability & Paper-Grade Statistics:** Seeded bootstrap CIs, exact/chi-square McNemar tests, paired bootstrap differences, Cohen's/Fleiss' kappa, Krippendorff's alpha, Gwet's AC1, and cross-family judge error correlation (φ).
- **Reproducible Exports & Local BYOK UI:** Deterministic `bundle.zip`, `report.md`, `results_table.tex`, and `citations.bib` exports, plus a loopback-only local UI with strict token/origin/CSP checks and in-memory key handling.

> *Research tool, not a medical device. `medeval-lab` has no clinical validation; automated tests and Ubuntu/Windows CI run offline on mock transports and synthetic data.*

## Other public projects

- **[health-cli-projects](https://github.com/chetanyamalhotra-jpg/health-cli-projects)** — small educational Python CLIs: a bounded drug-dose calculator, a local SQLite patient-record manager, and a BMI calculator. Input validation, `pytest`, `ruff`, and GitHub Actions CI. Explicitly not clinically validated and not for real patient data.

## How I work

- Automated tests, browser checks, lint, secret scans, and OSS audits run in CI on Ubuntu and Windows; Dependabot keeps dependencies current.
- Documentation leads with limitations and what is *not* verified, not just features.
- Small, reviewable changes with commit messages that explain why.

## Stack

Python · FastAPI · pytest · Playwright · ruff · SQLite · GitHub Actions · lm-evaluation-harness · statistical agreement & reliability methods

---

*Open to review or collaboration — open an issue on any repository.*
