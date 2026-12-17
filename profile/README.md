# TruAgent

**The Environment Layer for the Agentic AI Stack.**

[Website](https://truagent-world.github.io/) · [Case Studies](https://truagent-world.github.io/TruLab.html#exploration) · [Handbook](https://truagent-world.github.io/handbook.html) · [S4 Lab](https://mincyu.github.io/)

TruAgent gives multi-agent teams a realistic, isolated world to work in. Instead of testing on production systems, static benchmarks, or replayed tool responses, clone a **Scenario** into independent **Cases**, change one variable at a time (roles, permissions, locking, or team structure), and verify what actually happened from chat logs, aligned execution traces, and final world state.

- **Realism** — Shared mutable records, permissions, locking, and timed events carry real consequences and respond to new agent actions inside an isolated sandbox.
- **Observability** — Full traces of every **Run** go beyond pass or fail, capturing arrivals, messages, tool calls, conflicts, writes, and token usage on a shared timeline.
- **Scalability** — One reusable kernel extends cleanly to new domains (declarative L1 rules plus optional L2 Python `WorldHandler`) and runs isolated trials in parallel.

## Repositories

| Repository | Role |
| --- | --- |
| [**TruLab**](https://github.com/truagent-world/TruLab) | Core runtime kernel, CLI, and local web server (`trulab`) |
| [**Scenarios**](https://github.com/truagent-world/Scenarios) | Runnable `schema_version: "3.0"` scenario packages and starter template |
| [**Frontend**](https://github.com/truagent-world/Frontend) | Web UI: homepage, 5-step Quick Start builder, Trace Viewer, and compiled Handbook |
| [**Handbook**](https://github.com/truagent-world/Handbook) | Single source of truth for setup, quickstarts, concepts, scenario guides, and specs |

### How They Fit Together

```text
Frontend  (Web UI, Quick Start, Trace Viewer, compiled Handbook)
   ▲  ▲
   │  └─ compiled from ── Handbook  (Markdown docs & architecture diagrams)
   │
   └─ served locally by ─ TruLab    (Core kernel, CLI & local HTTP backend)
                             │
                             └─ validates & runs ── Scenarios  (Scenario / Case packages)
```

Place `TruLab`, `Scenarios`, and `Frontend` (plus `Handbook` when editing docs) as sibling directories:

```bash
git clone https://github.com/truagent-world/TruLab.git
git clone https://github.com/truagent-world/Scenarios.git
git clone https://github.com/truagent-world/Frontend.git
git clone https://github.com/truagent-world/Handbook.git   # optional: docs source
```

## Quick Start

```bash
cd TruLab
./setup.sh && source .venv/bin/activate
python3 -m trulab.web --session-admin --port 8766
```

Open `http://localhost:8766/` for the homepage or `http://localhost:8766/handbook.html` for the offline Handbook. For full prerequisites, CLI workflows, and troubleshooting, see the [Handbook](https://truagent-world.github.io/handbook.html) (or [TruLab](https://github.com/truagent-world/TruLab) for command shortcuts).

## Roadmap

- [ ] **More Scenarios & Cases** — Expand [Scenarios](https://github.com/truagent-world/Scenarios) with richer multi-agent domains, team topologies, and reusable experiment Cases.
- [ ] **Replay & Breakpoints** — Deterministic replay and checkpoint/breakpoint support to pause, inspect, and branch Runs mid-flight.
- [ ] **Trace Analysis & Issue Reporting** — Streamline collaboration-failure investigation, root-cause attribution, and shareable trace reports.

## Paper

Our paper introducing TruAgent's design and experimental findings is in preparation — stay tuned.

## Team & Contact

Powered by [S4 Lab](https://mincyu.github.io/).

| Name | Email |
| --- | --- |
| ZHENG Yihao | [225040496@link.cuhk.edu.cn](mailto:225040496@link.cuhk.edu.cn) |
| ZHAO Jiamu | [225040485@link.cuhk.edu.cn](mailto:225040485@link.cuhk.edu.cn) |
| FU Tianlin | [tianlinfu@link.cuhk.edu.cn](mailto:tianlinfu@link.cuhk.edu.cn) |
| WU Bohui | [bohuiwu1@link.cuhk.edu.cn](mailto:bohuiwu1@link.cuhk.edu.cn) |
| YU Minchen | [yuminchen@cuhk.edu.cn](mailto:yuminchen@cuhk.edu.cn) |
