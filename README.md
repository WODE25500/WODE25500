# WODE25500

### AI Agent Tooling · LLM Runtime · Context Optimization

I build open-source tooling for LLM-powered coding agents: harness integrations, context and token reduction, persistent memory, evaluation workflows, and secure cross-platform runtimes.

My current focus is building integrations around **DeepSeek Harness (DSH)** and **Codex**, with upstream contributions to **[microsoft/SkillOpt](https://github.com/microsoft/SkillOpt)**.

**Open to AI engineering roles involving:** AI agents, applied AI, LLM developer tooling, runtime infrastructure, and evaluation systems.

## Selected upstream contributions

### [microsoft/SkillOpt](https://github.com/microsoft/SkillOpt) · 10 merged pull requests

SkillOpt is a text-space optimizer that trains reusable natural-language skills for frozen LLM agents.

| Area | Contribution |
| --- | --- |
| Agent integration | Added a DeepSeek Harness integration to SkillOpt-Sleep plugins ([#237](https://github.com/microsoft/SkillOpt/pull/237)) |
| Security | Hardened command handling, dependency loading, path boundaries, exports, and the local WebUI ([#249](https://github.com/microsoft/SkillOpt/pull/249), [#264](https://github.com/microsoft/SkillOpt/pull/264)) |
| Concurrency | Added a thread-safe backend cache and safer export redaction ([#251](https://github.com/microsoft/SkillOpt/pull/251)) |
| Cross-platform | Fixed Windows command resolution, shell quoting, and PowerShell invocation paths ([#246](https://github.com/microsoft/SkillOpt/pull/246), [#250](https://github.com/microsoft/SkillOpt/pull/250)) |
| Evaluation | Added a systematic-debugging scenario pack for agent evaluation ([#254](https://github.com/microsoft/SkillOpt/pull/254)) |

## Featured projects

| Project | What it does |
| --- | --- |
| [dsh-skillopt](https://github.com/WODE25500/dsh-skillopt) | Turns recurring DSH sessions into validated reusable skills using replay and held-out quality gates |
| [dsh-token-diet](https://github.com/WODE25500/dsh-token-diet) | Zero-dependency toolkit for slimming large text, JSON, and CSV before it enters model context |
| [dsh-token-caveman](https://github.com/WODE25500/dsh-token-caveman) | Reduces output token usage by enforcing terse prose while preserving essential information |
| [dsh-codex](https://github.com/WODE25500/dsh-codex) | Codex CLI integration for one-shot tasks, repository reviews, session continuation, and read-only sandboxing |

## Engineering focus

- Agent harness adapters and tool runtimes
- Context efficiency, token budgeting, and persistent memory
- Evaluation gates and self-improvement loops for LLM agents
- Sandboxing, secret redaction, and cross-platform security
- Concurrency and reproducible runtime optimization

## Current work

I am currently working on evaluation concurrency, rollout caching, SearchQA micro-batching, and persistent Codex runtime transport for SkillOpt workflows.

## Let's connect

I am open to AI engineering roles, open-source collaborations, and practical conversations about agent runtimes and LLM tooling.

For opportunities, open an issue in this repository or reach out through my [GitHub profile](https://github.com/WODE25500).
