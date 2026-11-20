# chetanyamalhotra-jpg

Python developer working on **measurement and evaluation tooling for medical AI**.

## Current work

**medeval-lab** — a private Medical AI Evaluation Lab: a methods toolkit for auditing
medical benchmark items, defining literature-traced evaluation criteria, testing LLM
judges as measurement instruments, and reporting reliability honestly.

Seven packages: item validation and JSONL call logging (`core`), benchmark audit
(`audit`), a versioned criteria catalogue (`criteria`), metrics with
lm-evaluation-harness plugins (`metrics`), deterministic and LLM judges with a jury
(`judges`), and reliability statistics — Cohen/Fleiss/Krippendorff/ICC/AC1, bootstrap
CIs, McNemar, position and length bias probes (`reliability`).

Still private: there is no clinician reference standard yet, and the judge experiments
so far are pipeline tests on a mock backend. Documentation available on request.

## Public work

**[health-cli-projects](https://github.com/chetanyamalhotra-jpg/health-cli-projects)**
— small educational Python CLIs: a bounded drug-dose calculator, a local SQLite
patient-record manager, and a BMI calculator. Input validation, `pytest`, `ruff` and
GitHub Actions CI. Explicitly not clinically validated, and not for real patient data.

## How I work

- Tests and lint run in CI; Dependabot keeps dependencies current.
- Documentation leads with limitations and what is *not* verified, not just features.
- Small, reviewable changes, with commit messages that explain why.

## Stack

Python · pytest · ruff · SQLite · GitHub Actions · lm-evaluation-harness ·
statistical agreement measures

---

*Open to review or collaboration — open an issue on any repository.*
