# CHASSIS

### Agent oversight with evidence, explicit policy and human review

CHASSIS is a full-stack agent-operations console built with **React, TypeScript and Node.js**. It turns project-specific expectations into live report cards, escalates repeated failures to a human gate inbox, and adds a structured three-adviser council for competing interpretations of the evidence.

The engineering focus is defensive oversight: separate observation from advice, make policy decisions inspectable, and keep model-generated recommendations out of the council's execution path.

![Conceptual CHASSIS policy architecture: expectation sweeps feed severity-tiered gates, human review and an append-only audit log, with kill-switch and dead-man controls.](docs/assets/chassis_policy.webp)

*Conceptual architecture, not an application screenshot. Human authority is the design intent; the current local prototype's enforcement limits are documented in the [engineering case study](docs/engineering-case-study.md#authority-boundaries).*

[Read the engineering case study](docs/engineering-case-study.md) · [Explore the backend](server.mjs) · [Explore the React console](src/App.tsx)

## What the project demonstrates

| Engineering area | Implementation |
| --- | --- |
| Full-stack observability | React console backed by a plain `node:http` JSON API; Server-Sent Events stream manual expectation sweeps. |
| Policy-driven monitoring | Validated JSON profiles define expectations, schedules, severity and grading rubrics. Repeated critical failures become review gates. |
| Human review workflow | An inbox records approve/deny decisions and operator notes; gate state and failure streaks are persisted locally. |
| Structured AI integration | Three divergent adviser archetypes receive a pruned per-profile evidence packet and return validated JSON opinions with mandatory disagreement. |
| Defensive runtime controls | Monitoring canary, dead-man alerts, manual-sweep kill switch and MCP tool-schema drift reporting. |
| Operational traceability | Timestamped JSONL events are appended for runs, gates, decisions and council activity. Append-only application behavior is distinct from tamper-proof storage. |

## How oversight works

1. **Observe — Room A:** run the profile's expectations and a monitoring canary. The hosted executor implements HTTP, file and memory/disk metric checks; SQL and CLI are registered primitives that currently return skipped results.
2. **Evaluate — the policy wall:** grade results into A–F report cards. When the profile requires human review, a critical check must fail in at least two consecutive sweeps before raising a gate.
3. **Advise — Room B:** convene the Skeptic, Operator and Structuralist on scoped evidence. Matching warning-or-higher flags from at least two online advisers can raise an advisory gate.
4. **Review — the gate inbox:** an operator records a decision and optional note. The council provides recommendations; it has no tool-execution or gate-resolution interface.
5. **Record:** append events to a local JSONL audit file and persist safety-relevant state across restarts on a best-effort basis.

The council is a **three-perspective advisory design**. Separate prompts and temperatures encourage independent readings; the public bridge can route all three through the same model/provider. Provider diversity is not implied.

## Architecture and implementation scope

The frontend uses React 19, TypeScript, Vite and Tailwind CSS. The backend uses Node.js, the MCP SDK and a Python bridge for adviser calls. The console includes profile editing, report cards, a gate inbox, council opinions and an audit view, with intelligence, tactical and light themes.

The scheduler checks profiles every 30 seconds and uses each profile's shortest expectation schedule. Once a profile has completed a sweep, silence beyond twice that window can raise a dead-man gate. Those alerts are suppressed while the kill switch is armed.

**Current control scope:** the kill switch is checked at the start of manual CHASSIS sweeps. Scheduled sweeps and the separate general-purpose agent loop do not share that check. Open gates are review records, not a universal execution interlock. This is a trusted-local prototype; authenticated operator authority and deployment-grade isolation are hardening work.

The MCP handshake compares a truncated SHA-256 fingerprint of sorted tool names and input schemas to detect changes during the process lifetime. It reports drift for review; it does not establish tool safety or enforce permission boundaries.

See the [case study](docs/engineering-case-study.md) for the design choices, trade-offs and control limits.

## Run locally

Use **Node.js 20.19+ or 22.12+** for the included Vite 7 toolchain. The adviser bridge also needs `python3`.

```bash
npm install
npm run build       # tsc -b && vite build
npm start           # node server.mjs → http://localhost:4173
```

The backend serves the built frontend from `dist/`. `PORT` can override the default port. Optional scripts include `npm run dev` for the Vite development server, `npm run lint`, and `npm run preview` for the frontend build preview; preview alone does not provide the backend API.

The public adviser bridge tries `agent-gw` when a supported Kimi credential is configured, then the Pollinations fallback. The gateway path requires the Python `agent_gw` package. Provider access is environment-dependent; failed calls or invalid replies produce structured OFFLINE opinions. Adviser calls send their evidence packet to the selected provider, so use non-sensitive profiles for demonstrations.

## Repository guide

| Path | Purpose |
| --- | --- |
| [`server.mjs`](server.mjs) | Static host, JSON API, SSE sweeps, policy evaluation, scheduler and council orchestration. |
| [`advisor_llm.py`](advisor_llm.py) | Python adviser bridge with gateway and fallback routing. |
| [`src/`](src/) | React/TypeScript console and typed API client. |
| [`profiles/`](profiles/) | JSON project profiles and expectation definitions. |
| [`docs/engineering-case-study.md`](docs/engineering-case-study.md) | Defensive oversight case study and implementation boundaries. |
| [`docs/architecture.json`](docs/architecture.json) | Existing architecture specification. |
| [`docs/assets/`](docs/assets/) | Conceptual architecture figures used in the documentation. |

Runtime state stays local: `chassis-state.json` and `chassis-audit.jsonl` are gitignored. Keep credentials and private operational data outside version control.
