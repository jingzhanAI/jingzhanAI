# Hi there 👋

**AI engineer building agents that propose and systems that decide safely.**

My rule across every project: **AI proposes, people decide, code and tests enforce the rules.**
The model ranks or drafts; deterministic code checks eligibility, validates the answer, and records what happened.

## Projects

| Project | What it shows | Stack |
| --- | --- | --- |
| [**Santa Staffing Console**](https://github.com/jingzhanAI/santa-staffing-console) | When an elf calls out sick, code decides who is *eligible*, an LLM only ranks them, and a person approves. No eligible elf means the model is never called. Stale suggestions are marked out of date. Includes a demo video and 11 screenshots. | FastAPI, SQLite, Docker, pytest (82 tests) |
| [**SAS Agentic AI System**](https://github.com/jingzhanAI/SAS-Agentic-AI-system) | Agents that diagnose, repair, audit and check SAS 9.4 code in CI. Live evaluation: 5 planted SQL faults, all repaired queries matched the SAS reference, with an independent critic and a negative control. | Python, Claude API, SAS 9.4, GitHub Actions |
| [**SAS Workflow Automation**](https://github.com/jingzhanAI/SAS-Workflow-Automation) | The pipeline those agents run in: data quality gates, independent statistical recalculation, job recovery, performance benchmark, versioned releases. | SAS 9.4, Python, PowerShell, GitHub Actions |
| [**Fur Verdict**](https://github.com/jingzhanAI/fur-verdict-showcase) ([live](https://fur-verdict.jennymy005.workers.dev/)) | A playful AI courtroom for everyday disagreements. Model writes, server decides: strict JSON contract, per-device and global daily AI-call caps, prompt-injection-aware design. Source is private; the showcase has the architecture. | Cloudflare Workers + KV, Anthropic API |
| [**Hotel Operations Console**](https://github.com/jingzhanAI/hotel-operations-console) | Read-only operations workspace with role-based access, rebuilt on an open stack from a functional spec, with synthetic data and CI. | React, TypeScript, FastAPI, PostgreSQL, Docker Compose |
| [**JDI: Judicial Data Intelligence**](https://github.com/jingzhanAI/JDI) | Early stage: validates monthly county court statistics and flags unusual months. Never rules on a case. | FastAPI, PostgreSQL |

[Agentic AI System](https://github.com/jingzhanAI/Agentic-AI-system) is the map that links the agent projects.

<a href="https://github.com/jingzhanAI/santa-staffing-console">
<img src="https://raw.githubusercontent.com/jingzhanAI/santa-staffing-console/main/docs/img/01-review-inbox.png" alt="Santa Staffing Console review inbox: ranked replacements with the rule evidence behind each" width="720">
</a>

## Reusable engineering skills

[**ai-engineering-skills**](https://github.com/jingzhanAI/ai-engineering-skills) collects what these projects taught me as tested, copyable skills. There are 12, with 60 offline tests and a validator that runs in CI. A few that came from the projects above:

- **rules-first-ai-ranking**: code computes eligibility and evidence, the model only ranks, strict validation, nothing changes on failure.
- **reviewable-change-workflow**: named transactional actions, audit trail, stale-proposal detection, throwaway database branches.
- **agent-evaluation-harness**: planted faults, independent verifier and critic, negative control, replay without credentials, honest denominators.
- **readme-demo-capture**: regenerable screenshots and a captioned demo video for a README.

## How I work

- **Evidence over claims.** Results come with denominators, cost, and a written scope. Five planted faults is reported as five, not as a benchmark.
- **Failure is a designed path.** Invalid model output changes nothing and says why.
- **Disclosure.** Demos that use offline stand-ins for the model say so in the README.
- **I build with an AI coding assistant (Claude)** and test, mutate and verify what it writes.

## Open to

AI engineering and forward-deployed roles where an AI step has to be trustworthy: staffing and scheduling, data pipelines, code repair, review workflows. The quickest way to see my work is the [Santa Staffing Console demo](https://github.com/jingzhanAI/santa-staffing-console#demo) or the [evaluation write-up](https://github.com/jingzhanAI/SAS-Agentic-AI-system/blob/main/evaluation/phase11.md).
