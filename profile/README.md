# TruAgent

**The Environment Layer for the Agentic AI Stack.**

[Website](https://truagent-world.github.io/) · [Case Studies](https://truagent-world.github.io/TruLab.html#exploration) · [Handbook](https://truagent-world.github.io/handbook.html) · [S4 Lab](https://mincyu.github.io/)

TruAgent gives each trial its own copy of a working environment — separating **Environment in the World** (shared records, services, permissions, and events), **Agent** (model, tools, and instructions), and **Task** (goal, workflow, and checks on the final state). Reset the environment, change one condition (roles, permissions, locking, or team structure), and compare the outcomes from chat logs, aligned traces, and final world state.

- **Realism** — Shared mutable records and real consequences beyond toy tasks, responding to new agent actions inside an isolated sandbox.
- **Observability** — Full traces of every task beyond pass or fail, capturing arrivals, messages, tool calls, conflicts, writes, and token usage on a shared timeline.
- **Scalability** — Run many **Cases** and repeated trials in parallel on lightweight, disposable environment copies from one reusable kernel.

## Repositories

| Repository | Role |
| --- | --- |
| [**TruLab**](https://github.com/truagent-world/TruLab) | Core runtime kernel, CLI, and local web server |
| [**Scenarios**](https://github.com/truagent-world/Scenarios) | Runnable `schema_version: "3.0"` scenario packages and starter template |
| [**Frontend**](https://github.com/truagent-world/Frontend) | Web UI: homepage, 5-step Quick Start builder, Trace Viewer, and compiled Handbook |
| [**Handbook**](https://github.com/truagent-world/Handbook) | Single source of truth for setup, quickstarts, concepts, scenario guides, and specs |

## Roadmap

- [ ] **More Scenarios & Cases** — Expand [Scenarios](https://github.com/truagent-world/Scenarios) with richer multi-agent domains, team topologies, and reusable experiment Cases.
- [ ] **Replay & Breakpoints** — Deterministic replay and checkpoint/breakpoint support to pause, inspect, and branch Runs mid-flight.
- [ ] **Trace Analysis & Issue Reporting** — Streamline collaboration-failure investigation, root-cause attribution, and shareable trace reports.

*…and more to come on our longer-term roadmap.*

## Paper

Our paper introducing TruAgent's design and experimental findings is in preparation — stay tuned.

## Team & Contact

Powered by [S4 Lab](https://mincyu.github.io/group/).

| Name | Email |
| --- | --- |
| ZHENG Yihao | [225040496@link.cuhk.edu.cn](mailto:225040496@link.cuhk.edu.cn) |
| ZHAO Jiamu | [225040485@link.cuhk.edu.cn](mailto:225040485@link.cuhk.edu.cn) |
| FU Tianlin | [tianlinfu@link.cuhk.edu.cn](mailto:tianlinfu@link.cuhk.edu.cn) |
| WU Bohui | [bohuiwu1@link.cuhk.edu.cn](mailto:bohuiwu1@link.cuhk.edu.cn) |
| YU Minchen | [yuminchen@cuhk.edu.cn](mailto:yuminchen@cuhk.edu.cn) |
