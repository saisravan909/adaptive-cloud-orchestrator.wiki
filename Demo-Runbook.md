# Demo Runbook: Reproduce Run #15

**Quick Links:** [Wiki Home](Home) | [GitHub Actions (Benchmark Runs)](https://github.com/saisravan909/adaptive-cloud-orchestrator/actions) | [Interactive Showcase](https://saisravan909.github.io/adaptive-cloud-orchestrator/)

> **Overview:** Step-by-step guide to inspect and reproduce **Run #15** of the **Adaptive Cloud Orchestrator** synthetic benchmark, including baseline metrics, workflow parameters, and frequently asked questions.

---

## Run #15 Snapshot

- **Commit / Branch:** `main` (`5d4205f`), 41s duration, `synthetic_stub` mode
- **Workload:** `seed=42`, `concurrency=25`, `timeout_rate=0.10`, `tasks=120` (100-unit apartment maintenance desk analogy)
- **Artifacts:** `results.csv` and `summary.md` (available in the GitHub Actions run bundle)
- **Expected vs. Actual:** `synthetic_stub` executes deterministically with zero policy violations. `Mean Correctness = 0.0000` is an **intentional visibility signal** from `score_result` (flagging a grader/stub format mismatch), not a runtime crash.

| Baseline | Mean Correctness | p95 Latency (ms) | Total Tokens | Total Cost (USD) | Policy Violations | Recovery Rate |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `deterministic` | 0.0000 | 599.22 | 0 | $0.2400 | 0 | 34.17% |
| `single_agent` | 0.0000 | 639.29 | 100,800 | $0.5424 | 0 | 34.17% |
| `fixed_multi_agent` | 0.0000 | 727.23 | 522,000 | $2.2860 | 0 | 34.17% |
| `adaptive_controller` | 0.0000 | **505.48** | **88,200** | **$0.5226** | 0 | **100.00%** |

---

## How to Reproduce the Benchmark

1. Open **Actions → Synthetic Orchestration Benchmark → Run workflow** on `main`.
2. **Baseline run:** Keep the default parameters (`seed=42`, `concurrency=25`, `timeout_rate=0.10`).
3. **Stress-test comparison (optional):** Run a second workflow with adjusted inputs (for example, `seed=99`, `concurrency=15`, `timeout_rate=0.25`) to compare latency and timeout recovery side by side.
4. **Inspect artifacts:** Download `results.csv` and `summary.md` from the completed run's **Artifacts** section.

---

## Frequently Asked Questions

- **Why is `Mean Correctness` `0.0000`?**
  After tightening `score_result`, stub outputs no longer match the expected grading format. `0.0000` is kept visible rather than masked, and the normalization fix is tracked in `src/validator.py`.
- **Does Run #15 call live LLMs or production APIs?**
  No. Run #15 executes in `synthetic_stub` mode for deterministic, zero-cost CI reproducibility. Live mode is gated behind explicit tests (`tests/test_live_mode.py`) and cost controls.
- **How is the interactive showcase deployed?**
  To keep **Repository Policy Hygiene** strict and prevent static HTML commits in `main`, the interactive showcase is built and published via GitHub Actions (`.github/workflows/pages.yml`).
- **Are there any known maintenance items?**
  Yes—updating GitHub Actions runner steps for Node.js 24 deprecation notices is queued as a follow-up PR.