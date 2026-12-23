# Adaptive Cloud Orchestrator
### Reproducible Synthetic Benchmarking for Adaptive Multi-Agent Cloud Routing

> **Executive Takeaway:** Routing routine work away from multi-agent committees cuts simulated token chatter by **83.1%**, lowers cost by **77.1%**, improves p95 tail latency by **30.5%**, and lifts timeout recovery from **34.17%** to **100.00%**—with **0 policy violations** on Run #15 (`synthetic_stub`, seed `42`, 120 tasks, concurrency `25`, 10% injected timeout rate).

> **Honesty & Scope Note:** Run #15 uses synthetic stub execution (no live LLM calls or production servers). `Mean Correctness` reads `0.0000` across all baselines because a recent scorer tightening exposed a format mismatch between the grader and stub output—kept visible rather than masked.

---

## Visual Walkthrough

![Run #15 Executive Infographic](https://raw.githubusercontent.com/saisravan909/adaptive-cloud-orchestrator/main/docs/example infographic.png)

*(Upload `run15-infographic.png` to `docs/` in your main repo, or change the path to `assets/run15-infographic.png` if pushing directly to the Wiki repo.)*

---

## All Four Baselines: Run #15 Full Comparison

| Baseline | Plain-English Analogy | Mean Correctness | p95 Latency (ms) | Total Tokens | Total Cost (USD) | Policy Violations | Recovery Rate |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `deterministic` | Fixed paper checklist; no retry on dropped calls | 0.0000 | 599.22 | 0 | $0.2400 | 0 | 34.17% |
| `single_agent` | One handyman per ticket; no retry loop | 0.0000 | 639.29 | 100,800 | $0.5424 | 0 | 34.17% |
| `fixed_multi_agent` | 3-person committee on every ticket | 0.0000 | 727.23 | 522,000 | $2.2860 | 0 | 34.17% |
| `adaptive_controller` | Triage dispatcher + escalation + retry | 0.0000 | **505.48** | **88,200** | **$0.5226** | 0 | **100.00%** |

- **Run Metadata:** Synthetic Orchestration Benchmark **#15** on `main` (`5d4205f`), 41s duration, 1 artifact bundle (`results.csv`, `summary.md`).

---

## Routing Flow (100-Unit Apartment Desk Analogy)

```mermaid
flowchart LR
    T["120 Repair Tickets<br/>100 Units, 10% Drop Rate"] --> D{"Adaptive Controller"}
    D -->|Routine Check| C["Deterministic Checklist<br/>$0.24 - Low Chatter"]
    D -->|Standard Issue| S["Single Agent<br/>$0.54 - 639.29 ms"]
    D -->|High Ambiguity / Load Gate| M["Multi-Agent Committee<br/>Avoided on Routine Work"]
    D -->|Timeout Detected| R["Bounded Retry<br/>100.00% Recovery"]
```

---

## Why Organizations Care

- **Stop paying committee tax:** Avoid running multi-agent deliberation on tasks a rule check or single pass can resolve.
- **Protect tail SLAs:** Measure p95 latency and recovery under injected faults—not just happy-path averages.
- **Audit-ready governance:** Deterministic seeds, fail-closed live-mode tests (`tests/test_live_mode.py`), zero policy violations, and downloadable CSV/Markdown artifacts.
- **Truthful CI gates:** A `0.0000` correctness score after tightening `score_result` catches contract drift before production.

<details>
<summary><strong>Math & Formula Breakdown (Click to expand)</strong></summary>

- **Token reduction vs. committee:** `(522,000 - 88,200) / 522,000 = 83.1%`
- **Cost reduction vs. committee:** `($2.2860 - $0.5226) / $2.2860 = 77.1%`
- **Cost reduction vs. single agent:** `($0.5424 - $0.5226) / $0.5424 = 3.7%`
- **p95 latency improvement vs. committee:** `(727.23 - 505.48) / 727.23 = 30.5%`
- **Recovery rate:** `120 / 120 = 100.00%` (`adaptive_controller`) vs. `41 / 120 = 34.17%` (fixed baselines)

</details>

<details>
<summary><strong>Live Conference Demo Runbook & Known Issues</strong></summary>

1. Open **Actions -> Synthetic Orchestration Benchmark -> Run workflow** on `main`.
2. Baseline run: `seed=42`, `concurrency=25`, `timeout_rate=0.10`.
3. Stress contrast run: `seed=99`, `concurrency=15`, `timeout_rate=0.25`.
4. **Known issues:** Align `result.findings` and `ground_truth_faults` normalization in `src/validator.py` to resolve `0.0000` correctness; track GitHub Actions Node.js 24 runner updates in a follow-up PR.

</details>