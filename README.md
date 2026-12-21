# TWIN-BENCH

**A reproducible fault environment + benchmark for closed-loop order fallout remediation agents.**

> **Status: W1 — skeleton.** Nothing is implemented yet. This page documents the design. Results appear only when measured.

## The problem
You cannot honestly evaluate a remediation agent against a production network, and hand-written test cases miss the messy reality of order fallout: stale inventory, partial failures, config drift, duplicate delivery. Without a shared, seeded environment, every "my agent fixes 90% of fallouts" claim is unfalsifiable.

## What it provides
A synthetic telco environment that any agent — rules-only, RAG, ReAct, or planner-based — runs against with identical tasks and identical fault seeds, so results are comparable.

```
        agent under test
              │  MCP tools (read / write scopes)
              ▼
   ┌────────────────────────────┐
   │  simulated NMS / EMS       │
   │  elements = state machines │
   │  + seeded fault injection  │
   └────────────────────────────┘
              │  orders + telemetry
              ▼
        benchmark scorer
```

## Fault modes (planned — seeded, reproducible)
| Mode | What it simulates |
|---|---|
| Partial failure | Step reports success, downstream effect missing |
| Stale inventory | Read returns outdated resource state |
| Config drift | Element config diverges from intended |
| Timeout | Element never responds |
| Duplicate delivery | Same order/message arrives twice |
| Version skew | Catalog/schema version mismatch |

## Planned components
- [ ] Network-element state machines (NMS/EMS)
- [ ] Seeded fault-injection API (six modes above)
- [ ] Synthetic order + telemetry generator — LOBs: B2C, SME, B2B enterprise, wholesale, shared services
- [ ] MCP tool surface (read vs write scopes)
- [ ] Benchmark task suites + baselines + held-out seeds

## Relationship
The environment [`fallout-zero`](https://github.com/saatvic008/fallout-zero) runs against. Grows underneath it from W2.

## Results
None yet. Numbers appear here only when measured.
