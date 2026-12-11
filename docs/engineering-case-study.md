# CHASSIS engineering case study

## Making agent oversight inspectable

CHASSIS turns operational evidence into reviewable decisions. A React/TypeScript console presents expectation results, policy gates and council opinions. A plain Node.js backend runs checks, streams manual sweeps over SSE and records operator decisions.

The central design choice is to separate three responsibilities: measuring the system, interpreting evidence and deciding what to do. Model advice is useful for finding gaps and competing explanations; it should not inherit execution authority from that usefulness.

[Back to the project homepage](../README.md)

## Authority boundaries

**Room A observes.** JSON profiles define project expectations and schedules. The runner produces measured results; the policy layer grades them and tracks consecutive failures. The current hosted executor supports HTTP, file and memory/disk metrics. SQL and CLI are accepted profile primitives but return explicit skipped results rather than performing those checks. A skipped result currently receives a passing band, so coverage must be read alongside the skip flag.

**Room B advises.** The council receives a pruned packet for one profile: check results, sweep age, relevant gates and recent decisions. It receives neither the global audit tail nor other profiles' telemetry. The packet includes policy declarations such as forbidden surfaces and `maxTools`; profile validation caps `maxTools` at eight. Those declarations describe scope, while the council call itself has no tool-execution interface.

**The operator decides.** The inbox accepts approve/deny decisions with notes and timestamps. Council output cannot resolve a gate or execute a proposed action. Policy code can raise gates from council convergence, leaving the decision in the inbox.

This is a trusted-local prototype. Operator endpoints do not establish authenticated human identity, and gates are records for review rather than a universal execution interlock. The separate general-purpose agent loop is outside the council workflow. Stronger deployment boundaries would require authenticated operator access, isolated execution and shared enforcement across every run path.

## Expectations, gates and the monitoring canary

Profiles declare severity as `info`, `warning` or `critical`, plus grading rubrics for A–F report cards. HTTP checks compare status and report latency bands. File checks inspect existence and size; metric checks inspect free memory or disk headroom.

A critical failure raises a gate when the profile enables `criticalRequiresHuman` and the same check fails in at least two consecutive sweeps. This is temporal confirmation of one signal, not two independent sensors. Successful checks reset the streak. Persisted streaks preserve that context across ordinary restarts.

The canary is an HTTP probe expected to fail. An unexpected success raises a monitoring-integrity gate. The scheduled path stops that sweep after an unexpected canary success; the manual path raises the gate and continues. A canary tests one assumption about the runner, rather than proving the whole monitoring system correct.

The shared gate helper deduplicates open gates for a profile/check and caps its queue at five open gates. That keeps the inbox bounded, with a trade-off: additional signals may not create new gate records while the queue is full. The MCP drift path creates gates separately.

## Kill switch and dead-man scheduler

The kill-switch setting is persisted and checked before a manual CHASSIS sweep starts. An armed switch blocks that manual run and records the reason. It does not cancel a sweep already in progress. Scheduled sweeps and the separate agent loop currently do not apply the same check.

The in-process scheduler ticks every 30 seconds and runs a profile at its shortest expectation interval. After at least one completed sweep, silence beyond twice that interval can raise a dead-man gate. The stale-run alert is suppressed while the kill switch is armed.

This dead-man check can detect stale completion timestamps while the Node process remains active. It cannot report its own total process outage; that needs an external watchdog. The scheduler also has no per-profile in-flight lock, so long sweeps can overlap. Centralized stop checks, single-flight scheduling and external liveness monitoring are the next control-hardening steps.

## A structured three-adviser council

![Conceptual council architecture: Skeptic, Operator and Structuralist independently interpret scoped evidence, produce structured verdicts and record disagreement; agreement can raise an advisory gate.](assets/chassis_council.webp)

*Conceptual architecture, not a screenshot. The three lanes represent adviser perspectives, not three guaranteed model providers.*

| Adviser | Perspective | Intended contribution |
| --- | --- | --- |
| Skeptic / Sentry | Distrust apparent success. | Identify false greens, unmeasured risks and monitoring blind spots. |
| Operator | Prioritize actionable evidence. | Reduce noise and focus attention on near-term operational decisions. |
| Structuralist / Lattice | Connect signals across checks. | Identify shared dependencies, drift and possible cascades. |

Each adviser gets its own directive and temperature, reads the same scoped packet and produces a separate opinion. The server does not feed earlier advisers' opinions into later calls. Independence here means separate prompted readings; the bridge can use the same underlying model/provider for all three.

The output contract includes adviser identity, verdict, risk level, confidence, anomalies, action items and a mandatory `disagreement` field. The server parses and validates core fields, bounds list lengths and normalizes item values. It retries a failed opinion once, then substitutes a structured OFFLINE opinion. Offline advisers are excluded from online convergence calculations; the per-adviser status remains important when reading the aggregate verdict.

At least two online advisers must flag the same check, or the same anomaly slug when no check is supplied, at warning severity or higher to raise an advisory gate. Agreement prompts human review; it does not authorize an action. Disagreement is retained in the opinions so the console can show competing interpretations instead of only a single aggregate label.

The Python bridge tries the configured gateway path and then a public fallback. Evidence leaves the local process on provider calls. Profile pruning reduces exposure, but it is not an automatic secret scrubber; demonstration packets should contain non-sensitive data.

## Append-only logging versus tamper-proof storage

The backend appends timestamped JSON events to `chassis-audit.jsonl` using append mode. It also keeps a bounded in-memory tail for the console. Events cover runs, gates, operator decisions and council activity. `chassis-state.json` stores gates, kill-switch state, failure streaks, completion times and council state; writes are serialized to avoid interleaving.

**Append-only describes how the application writes the log.** The file has no cryptographic chain, signatures or immutable storage policy. A process or user with filesystem write access can alter it. Persistence is best-effort, and the console's in-memory audit tail is not reloaded from disk on restart. The project therefore claims operational traceability, not tamper-proof evidence or guaranteed durable storage.

A production design would add explicit write-failure handling, retention policy, access controls and an independently protected audit destination. If tamper evidence is required, signed or hash-linked records would need a protected external anchor.

## MCP drift detection and engineering trade-offs

The handshake sorts tool names, combines them with input schemas and stores a truncated SHA-256 fingerprint. A changed fingerprint raises a schema-drift gate for review. The baseline is process-local; it is not persisted with the safety state. Schema comparison detects interface changes, not changes in tool behavior or whether a tool is safe to use.

CHASSIS makes useful boundaries visible in a compact full-stack prototype: checks remain inspectable, advisory output has a machine-readable contract, and review decisions have a recorded lifecycle. The next engineering milestone is to turn the documented human-authority intent into authenticated, consistently enforced controls across manual, scheduled and general-purpose execution.

## Public implementation references

- [`server.mjs`](../server.mjs): expectation executor, policy gates, council validation and convergence, audit/state persistence, MCP handshake and scheduler.
- [`advisor_llm.py`](../advisor_llm.py): provider selection and structured bridge errors.
- [`src/api.ts`](../src/api.ts): typed console API calls and SSE parsing.
- [`package.json`](../package.json): frontend/backend dependencies and build/run scripts.
- [`.gitignore`](../.gitignore): local runtime state and audit exclusions.
