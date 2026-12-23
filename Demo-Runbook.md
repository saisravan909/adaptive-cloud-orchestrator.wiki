# Demo Runbook: Live Conference Walkthrough

**Quick Links:** [Wiki Home](Home) | [GitHub Actions (Benchmark Runs)](https://github.com/saisravan909/adaptive-cloud-orchestrator/actions) | [Interactive Showcase (Pending `pages.yml` green)](https://saisravan909.github.io/adaptive-cloud-orchestrator/)

> **Goal:** Deliver a crisp, high-credibility live walkthrough of **Adaptive Cloud Orchestrator** using verified **Run #15** results, an intuitive helpdesk analogy, and transparent CI disclosures.

---

## Pre-Stage Tab Setup (3 Tabs)

1. **Tab 1 — Story & Visuals:** Wiki **Home** (Run #15 infographic, 4-baseline table, custom `_Sidebar`).
2. **Tab 2 — Interactive Showcase:** GitHub Pages URL (`https://saisravan909.github.io/adaptive-cloud-orchestrator/`) once deployed via GitHub Actions (fall back to the Wiki infographic if offline).
3. **Tab 3 — Ground Truth:** **Actions → Synthetic Orchestration Benchmark #15** summary + downloadable artifact bundle (`results.csv`, `summary.md`).

---

## Verified Baseline Reference (Run #15)

- **Commit / Branch:** `main` (`5d4205f`), 41s duration, `synthetic_stub` mode
- **Workload:** `seed=42`, `concurrency=25`, `timeout_rate=0.10`, `tasks=120` (100-unit apartment maintenance desk analogy)
- **Expected vs. Actual:** `synthetic_stub` executes deterministically with zero policy violations; `Mean Correctness = 0.0000` is an **intentional visibility signal** from `score_result` (flagging a grader/stub format mismatch), not a runtime crash.

| Baseline | Mean Correctness | p95 Latency (ms) | Total Tokens | Total Cost (USD) | Policy Violations | Recovery Rate |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `deterministic` | 0.0000 | 599.22 | 0 | $0.2400 | 0 | 34.17% |
| `single_agent` | 0.0000 | 639.29 | 100,800 | $0.5424 | 0 | 34.17% |
| `fixed_multi_agent` | 0.0000 | 727.23 | 522,000 | $2.2860 | 0 | 34.17% |
| `adaptive_controller` | 0.0000 | **505.48** | **88,200** | **$0.5226** | 0 | **100.00%** |

---

## 60-Second Stage Script

1. **Hook (15s):** *"Picture a 100-unit apartment desk handling 120 tickets with 10% dropped calls. Sending every ticket to a 3-person committee costs $2.29 and hits 727 ms at p95."*
2. **Payoff (15s):** *"Our `adaptive_controller` cuts chatter by **83.1%**, cost by **77.1%** ($0.52), p95 latency by **30.5%** (505 ms), and recovers **100.00%** of dropped calls with **0 policy violations**."*
3. **Interactive Moment (15s):** Switch to the Pages showcase (if live), drag the timeout rate to stress-test the projection, and show the PDF brief export.
4. **Credibility Close (15s):** Point directly to `0.0000` correctness and the `hygiene` guardrails—explain that honest contract-mismatch reporting beats faked green scores.

---

## Live GitHub Actions Execution Steps

1. Open **Actions → Synthetic Orchestration Benchmark → Run workflow** on `main`.
2. **Baseline check:** Confirm `seed=42`, `concurrency=25`, `timeout_rate=0.10`.
3. **Contrast run (optional):** Trigger a second run with higher stress (for example, `seed=99`, `concurrency=15`, `timeout_rate=0.25`).
4. **Archive proof:** Download `results.csv` and `summary.md` from the run's Artifacts panel for post-talk follow-ups.

---

## Hard Q&A Cheat Sheet

- **"Why is `Mean Correctness` `0.0000`?"**
  After tightening `score_result`, stub outputs no longer match the expected grading format. We left `0.0000` visible instead of masking it, and track the normalization fix in `src/validator.py`.
- **"Did Run #15 call live LLMs or production APIs?"**
  No—Run #15 ran in `synthetic_stub` mode for deterministic CI comparison. Live mode is gated behind explicit tests (`tests/test_live_mode.py`) and cost controls.
- **"Why wasn't `docs/index.html` committed to `main`?"**
  Our **Repository Policy Hygiene** workflow blocks forbidden static files in `main`. We deploy the interactive showcase via GitHub Actions Pages (`.github/workflows/pages.yml`) so hygiene stays green.
- **"What about the Node.js deprecation warning in Actions?"**
  Logged as a follow-up maintenance item to review Node.js 24 runner transitions for checkout, Python setup, and artifact upload actions.

---

## Fallback Plan if Wi-Fi or Pages Misbehaves

- Stay on **Wiki `Home`** (all key charts and tables are already rendered).
- Reference the pre-captured **Run #15** summary screenshot and artifact filenames (`results.csv`, `summary.md`).
- Keep `_Sidebar` free of any 404 links until `pages-build-deployment` is green.

---

## After-Action Notes (Update Post-Talk)

- **Contrast Run ID & Parameters:** *(To be recorded after live demo)*
- **Top Audience Questions & Follow-Up PR:** *(Log key Q&A and next PR number here)*