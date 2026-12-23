# Adaptive Cloud Orchestrator

> **Smart triage beats blind committees.** Dynamic routing cuts simulated multi-agent AI chatter by **83.1%**, lowers cost by **77.1%**, speeds up p95 tail latency by **30.5%**, and lifts timeout recovery from **34.17%** to **100.00%**—with **zero policy violations** and reproducible GitHub Actions artifacts.

> **Scope & Honesty Notice:** Run #15 executed in `synthetic_stub` mode (no live LLM calls or production servers). `Mean Correctness` reads `0.0000` across all baselines because a recent scorer tightening exposed a format mismatch between the grader and stub outputs—kept visible rather than masked.

---

## At a Glance: Run #15 Snapshot

| Metric | Fixed Committee (`fixed_multi_agent`) | Smart Dispatcher (`adaptive_controller`) | Takeaway |
| --- | ---: | ---: | --- |
| **Recovery Rate** | 34.17% | **100.00%** | Retries & escalation save dropped calls |
| **p95 Latency** | 727.23 ms | **505.48 ms** | **30.5%** faster tail response |
| **Total Tokens** | 522,000 | **88,200** | **83.1%** less AI chatter |
| **Total Cost (USD)** | $2.2860 | **$0.5226** | **77.1%** lower simulated bill |
| **Policy Violations** | 0 | **0** | Guardrails held across all 120 tasks[cite: 6] |
| **Mean Correctness** | 0.0000 | **0.0000** | Flagged grader format mismatch (actionable)[cite: 6] |

- **Verified Run:** Synthetic Orchestration Benchmark **#15** on `main` (`5d4205f`), 41s duration[cite: 6]
- **Parameters:** `mode=synthetic_stub`, `seed=42`, `concurrency=25`, `timeout_rate=0.10`, `tasks=120`[cite: 6]
- **Artifacts:** `results.csv` and `summary.md` (download from the Actions run bundle)

---

## The Everyday Analogy: 100-Unit Apartment Desk

Imagine running the maintenance desk for a **100-apartment building** handling **120 repair tickets** at rush hour (**25 concurrent**), where **10% of phone calls randomly drop**[cite: 6].

```text
Old Way (fixed_multi_agent)
  Ticket ──▶ 3-Person Committee ──────────────────────────▶ Slow (727.23 ms) | $2.29 | 34.17% Recovered

Adaptive Way (adaptive_controller)
  Ticket ──▶ Smart Dispatcher ──▶ Checklist / Handyman / Retry ──▶ Fast (505.48 ms) | $0.52 | 100.00% Recovered
