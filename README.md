\# TWIN-BENCH



A synthetic telco environment and benchmark for evaluating closed-loop order fallout remediation agents.



\## Why this exists

Remediation agents cannot be honestly evaluated against production networks, and hand-written test cases don't capture the messy reality of order fallout: stale inventory, partial failures, config drift, duplicate delivery. TWIN-BENCH provides a reproducible, seeded fault environment so any agent — rules-only, RAG, ReAct, or planner-based — can be measured on the same tasks with the same seeds.



\## What it will contain (planned — not built yet)

\- Simulated network elements (NMS/EMS) as state machines with configurable fault injection

\- Six seeded fault modes: partial failure, stale inventory, config drift, timeout, duplicate delivery, version skew

\- Synthetic order and telemetry generator across LOBs (B2C, SME, B2B enterprise, wholesale, shared services)

\- MCP tool surface for agents, with read vs write scopes

\- Benchmark task suites with baselines and held-out seeds



\## Relationship

This is the environment the `fallout-zero` repo runs against. The twin grows underneath it from W2.



\## Results

None yet. Numbers appear here only when measured.



\## Status

W1: repository skeleton. Nothing is implemented yet.

