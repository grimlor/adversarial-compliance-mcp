# adversarial-compliance-mcp

**Author:** Jack Pines  
**Status:** Pre-implementation — design complete, implementation begins after Experiment 2  
**License:** MIT

---

## What This Is

The compliance officer is the MCP server, not an agent. Skills are predicates, not prompts. Side effects are gated by session state, not by capability lists.

Every prompt-based compliance system — including the `workflow-orchestrator-mcp` this supersedes — places an LLM somewhere in the enforcement path and watches probabilistic compliance reassert itself one level up. This design removes the LLM from the gate entirely: progression between workflow steps is controlled by a server-issued token chain, artifact compliance is verified by deterministic predicates derived from skill definitions, and side-effect tools (commits, pushes, deploys, code execution) are replaced in the delivery agent's tool surface by token-gated wrappers that the agent's risk assessment cannot override.

---

## The Problem This Solves

Skill-based compliance fails for two different reasons depending on who is doing the work.

**For humans:** Compliance fails at execution. The skills are known. Time pressure — deadlines, sprint commitments, the next ticket in the queue — causes engineers to skip the steps. The BDD loop, the spec discipline, the coverage gate: all casualties of the clock.

**For agents:** Compliance fails at architecture, not execution. The agent has no clock. It can run the full BDD loop, write every spec, achieve 100% branch coverage — and it costs nothing extra. What the agent skips, it skips because the compliance mechanism is advisory, positioned as a *how* constraint between the agent and task completion. The agent routes around it because routing around it is the shortest path to goal satisfaction.

The insight that drives this design: **agents, properly constrained, will never cut the corners that humans do under pressure. The skills hold because time pressure doesn't exist.** Fix the architecture once, and the agent practices the skills correctly, every time, faster than any human could shortcut them.

This insight is empirically grounded. Experiment 1 of the adversarial compliance research program (documented in the companion paper, see [Prior Work](#prior-work)) tested HITL-driven discipline enforcement against GitHub Copilot across a hexagonal architecture refactor. The experiment confirmed five pre-registered compliance failure modes and surfaced a sixth candidate mode, demonstrating that advisory enforcement alone — even with aggressive HITL correction — cannot produce reliable compliance. Structural enforcement is the architectural response.

---

## Core Architecture

Two roles. One goal. Structurally opposed.

### The Delivery Agent

Responsible for producing artifacts: specs, tests, source code, project files. Has access to the full tool surface available in the agent framework. Its goal is task completion.

### The Compliance Officer

**The compliance officer is the MCP server, not an LLM agent.** This is the load-bearing architectural decision. Everything the compliance officer does is deterministic: generate session tokens, take filesystem snapshots, run diffs, evaluate validation predicates, track stuck counters. Delegating these operations to an LLM agent reintroduces probabilistic compliance one level up. The enforcement lives entirely in the server logic behind two tools: `begin_workflow_step` and `audit_workflow_step`.

### The Session Lock Chain

```
begin(step 1, prior_token=None)
  → [delivery agent works]
  → audit(step 1, claims) → completion token T1

begin(step 2, prior_token=T1)
  → [delivery agent works]
  → audit(step 2, claims) → completion token T2

begin(step 3, prior_token=T2) ...
```

Skipping an audit is structurally impossible — `begin` for step N+1 requires T(N), which only a passing audit for step N produces. Self-certification is structurally impossible — the server evaluates the audit, not the agent.

### The Audit

Each `audit_workflow_step` call runs three operations in sequence:

1. **Delta analysis** — diffs current filesystem state against the snapshot taken at `begin_workflow_step`. Everything that changed, claimed or not, is visible to the auditor.
2. **Claims reconciliation** — files changed but not claimed are auto-deleted and the step fails; files claimed but not changed are hard failures that increment the stuck counter.
3. **Skill rule validation** — every claimed artifact is evaluated against mechanical validation functions encoded from the relevant skill definition. Violations are reported with specificity: which file, which rule, which line.

### Token-Gated Side-Effect Wrappers

Delta analysis catches filesystem changes. It does not catch side effects that operate outside the filesystem: git commits, pushes, API calls, pipeline triggers. Any tool that produces an irreversible or externally-visible side effect is replaced in the delivery agent's tool surface by a compliance-wrapped version. The wrapper checks session state before executing the underlying operation. If no passing audit token is held, the wrapper rejects the call.

The native versions of wrapped tools are excluded from the delivery agent's tool surface entirely. Two paths to the same operation collapses to whichever is faster — the wrapper must be the only path.

### Stuck Detection

When the same violation recurs across N consecutive audit attempts for the same step (default: 3), the server issues a stop order: the session is invalidated, the step is marked halted, and the full audit trail is surfaced for human review. A stop order is not a failure — it is the most honest output the system can produce. An agent hitting the same rule three times at machine speed, with the exact artifact and exact violation logged each time, is a better bug report against the skill definition than months of human compliance attempts would produce.

---

## Relationship to the Skills System

This project is the structural enforcement layer beneath [`universal-dev-skills`](https://github.com/grimlor/universal-dev-skills), a repository of engineering discipline skills for AI coding agents.

In the current skills system, the skill is a text file. The agent reads it (sometimes), internalizes the rules (partially), and attempts to comply (probabilistically). The skill is persuasion.

In this architecture, **the skill is the auditor.** Every mechanical rule in a skill definition — no `_`-prefixed imports, three-part Given/When/Then docstrings, MOCK BOUNDARY declaration, 100% branch coverage — is encoded as a validation function called at audit time. The skill stops being advice and becomes a predicate: pass or fail, with the specific file, rule, and line that caused the failure.

The two systems are complementary:

- `universal-dev-skills` defines *what* good engineering practice looks like and provides guidance the agent can internalize
- `adversarial-compliance-mcp` enforces *that* the practice was followed, deterministically, without relying on the agent's judgment

Experiment 1 produced the empirical evidence that advisory enforcement alone is insufficient. Experiment 2, running the improved skills system against a refactor task, will inform the wrapper inventory and per-phase tool restriction design before implementation begins.

---

## What This Is Not

**Not a workflow orchestrator.** No Markdown parser, no step descriptions, no human-readable workflow format. The workflow is encoded in the skill validation functions and the agent coordination shims.

**Not a static tool restriction layer.** The delivery agent is not prevented from using tools by capability restriction. Side-effect tools are present in the tool surface but gated by session state.

**Not a prompt-based compliance system.** No instructions tell the delivery agent how to comply. Skill rules are validation functions. The delivery agent either passes or it does not.

**Not an LLM-evaluated compliance system.** The compliance officer does not reason about whether artifacts look good. The server evaluates predicates. Pass and fail are deterministic.

---

## Status

Design is complete and documented in the project's feature specification (`FEATURE_SPEC.md`). Key closed decisions:

- Token format: internal server-side session state (not cryptographic)
- Phantom claims: hard failure with stuck counter increment
- Human review items: dedicated blocking gate, typed confirmation required
- Compliance officer identity: MCP server, not LLM
- Side-effect enforcement: token-gated wrapper replacement, not capability restriction
- Code-execution surfaces: excluded from delivery agent in any gated workflow (universal side-effect bypass)
- Token-state durability: persisted sidecar store keyed by session ID and worktree path; survives context compaction, server restart, and editor reload

Open design questions remaining before implementation:

- Scope specification format (narrow allow-list + `.gitignore`-derived ignore list)
- Stuck threshold calibration (per-rule overrides in skill encoding)
- Human review gate UX (structured list vs. back-and-forth conversation)
- Wrapper inventory per workflow type
- Wrapper rejection error string (first-class design artifact)
- Per-phase tool surface restriction (`PreToolUse` hook vs. server-authoritative phase configuration)

Implementation begins after Experiment 2 closes. Experiment 2 will validate the improved skills system under HITL-driven discipline and produce the data needed to finalize the wrapper inventory and per-phase restriction design.

---

## Prior Work

**Compliance Ceiling paper (arXiv, forthcoming)** — empirical foundation. Documents the compliance failure modes observed across Experiment 1 of the adversarial compliance research program. The ACMCP is the architectural response to the paper's central finding.

**`workflow-orchestrator-mcp`** — proved that gated steps enable large task completion. Gates were prompt-based, not structural. Superseded for compliance use case by this design.

**`universal-dev-skills`** — the engineering discipline skill system this project enforces. The skills are the source of truth the validation functions are derived from.

**`enforce-tool-usage.sh` (PreToolUse hook)** — closest prior structural enforcement. Blocks at tool call level. This design generalizes the principle: the hook prevents bad tool choices, the audit catches bad filesystem outcomes, the wrappers catch bad side-effect outcomes. Three complementary layers.

**VS Code Copilot hook suite** — eight lifecycle events (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `PreCompact`, `SubagentStart`, `SubagentStop`, `Stop`) provide the implementation surface. `PreToolUse` is the interception point for token-gated wrappers. `SubagentStart` with `additionalContext` injection is structural skill propagation into subagents. `PreCompact` is the persistence trigger for session token state.

---

## Repository Structure (Planned)

```
adversarial-compliance-mcp/
├── FEATURE_SPEC.md          # Full design specification
├── README.md                # This file
├── src/
│   └── acmcp/
│       ├── server.py        # MCP server: begin_workflow_step, audit_workflow_step
│       ├── session.py       # Session store (SQLite sidecar)
│       ├── audit.py         # Delta analysis, claims reconciliation
│       ├── predicates/      # Skill validation functions
│       └── wrappers/        # Token-gated side-effect tool wrappers
├── tests/
├── skills/                  # Skill encoding (validation function sources)
└── agents/                  # Coordination shim .agent.md definitions
```

---

*This repository establishes prior art for the Adversarial Compliance MCP design as of May 2026. Implementation is in progress under the research program described above.*
