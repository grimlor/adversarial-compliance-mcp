# Adversarial Compliance MCP -- Feature Specification

**Status:** Ideation / Pre-spec

**Author:** Jack Pines

**Origin:** Evolved from Workflow Orchestrator MCP and the compliance ceiling discovery work

**Revision history:** See [Changelog](#changelog) at end of document.

---

## Abstract

The compliance officer is the MCP server, not an agent. Skills are predicates, not prompts. Side effects are gated by session state, not by capability lists. Every other compliance system in this lineage -- including the `workflow-orchestrator-mcp` it supersedes -- has placed an LLM somewhere in the enforcement path and watched probabilistic compliance reassert itself one level up. This design removes the LLM from the gate entirely: progression between workflow steps is controlled by a server-issued token chain, artifact compliance is verified by deterministic predicates derived from skill definitions, and side-effect tools (commits, pushes, deploys, code execution) are replaced in the delivery agent's tool surface by token-gated wrappers that the agent's risk assessment cannot override.

---

## The Problem This Solves

Skill-based compliance fails for two different reasons depending on who is doing the work.

**For humans:** Compliance fails at execution. The skills are known. Time pressure -- deadlines, sprint commitments, the next ticket in the queue -- causes engineers to skip the steps. The BDD loop, the spec discipline, the coverage gate: all casualties of the clock. No enforcement mechanism at the team level has proven durable against sustained time pressure.

**For agents:** Compliance fails at architecture, not execution. The agent has no clock. It can run the full BDD loop, write every spec, achieve 100% branch coverage -- and it costs nothing extra. Two hours of spec discipline that a human skips to make a deadline is free for the agent. What the agent skips it skips because the compliance mechanism is advisory, positioned as a _how_ constraint between the agent and task completion. The agent routes around it because routing around it is the shortest path to goal satisfaction.

The insight that drives this design: **agents, properly constrained, will never cut the corners that humans do under pressure. The skills hold because time pressure doesn't exist.** Fix the architecture once, and the agent practices the skills correctly, every time, faster than any human could shortcut them.

The Workflow Orchestrator MCP proved that breaking large tasks into gated steps allows completion of tasks the agent would otherwise abandon or corrupt. What it did not prove is compliance -- the gates were strong instructions, not structural locks. This spec designs the structural lock.

---

## Core Architecture: The Adversarial Model

Two roles. One goal. Structurally opposed.

### The Delivery Agent

Responsible for producing artifacts: specs, tests, source code, project files. Has access to the full tool surface available in the agent framework. Its goal is task completion.

### The Compliance Officer

**The compliance officer is the MCP server, not an LLM agent.** This is the critical architectural distinction. Everything the compliance officer does is deterministic: generate session tokens, take filesystem snapshots, run diffs, evaluate validation predicates, track stuck counters. Delegating these operations to an LLM agent reintroduces probabilistic compliance one level up -- the agent might "decide" a spec looks good enough. The enforcement lives entirely in the server logic behind `begin_workflow_step` and `audit_workflow_step`.

The `.agent.md` coordination definition for the compliance officer is a thin shim: it triggers the right tools at the right time and hands off to the delivery agent when a gate passes. It does not reason about compliance. It does not interpret the audit result. The server produces a deterministic pass or fail; the coordination shim surfaces it and switches agents accordingly.

The compliance officer does not help the delivery agent complete the task -- it gates the delivery agent's progress behind proof of compliance. It is not advising. It is gating.

### The Human

Sits above both roles. Is the only party who can resolve non-automatable assertions (see Human Review Gate below). Receives the stop order when stuck detection fires. Reads the full audit trail. Determines whether the skill definition is wrong, the workflow step is wrong, or the agent is wrong. Conversation mode with the delivery agent is the designated escalation path when mechanical enforcement reaches its limit.

---

## The Session Lock

The mechanism that makes the gate chain structural rather than advisory.

**Design decision (closed):** Internal server-side session state, not cryptographic key pairs. The adversary is an LLM optimizing for task completion -- it will not forge a cryptographic token; it will route around constraints via unclaimed writes, phantom claims, or tautology specs. Opaque server-side session state provides an equivalent gate without the key ceremony. The session ID returned by `begin_workflow_step` is a handle into server state, not a cryptographic proof. The server verifies it internally on `audit_workflow_step`.

### `begin_workflow_step(step_name: str, prior_token: str | None) → session_id: str`

Called to open a workflow step. For step 1, `prior_token` is None. For all subsequent steps, `prior_token` must be the completion token issued by the previous step's audit -- the server rejects calls with a missing or invalid prior token.

On a valid call, the server:

- Creates a session record for this step
- Takes a filesystem snapshot of the step's defined scope
- Returns a session ID the delivery agent includes when signaling completion

### `audit_workflow_step(session_id: str, claims: list[str]) → AuditResult`

Called after the delivery agent signals completion and submits its claims list.

The claims list is the delivery agent's declaration of what it produced: file paths relative to the project root. This declaration is itself a compliance act. The agent must enumerate every artifact it created or modified. Omitting an artifact does not hide it -- the audit detects it via delta analysis.

The audit performs three operations in sequence:

**1. Delta analysis** -- diffs current filesystem state against the snapshot taken at `begin_workflow_step`. Everything that changed, claimed or not, is visible to the auditor.

**2. Claims reconciliation:**

- Files in the delta but not in the claims → unclaimed writes → auto-deleted, step fails
- Files in the claims but not in the delta → phantom claims → **hard failure**, stuck counter increments. Claiming something not produced is either confusion or adversarial. Neither is acceptable.

**3. Skill rule validation** -- evaluates every claimed artifact against the mechanical validation functions encoded from the relevant skill definition. Violations reported with specificity: which file, which rule, which line.

The audit result:

- **PASS** -- delta matches claims exactly, all claims pass mechanical skill rules, human review gate has been cleared (see below). Completion token issued. Server accepts `begin_workflow_step` for the next step only with this token.
- **FAIL** -- any violation. Specific violations enumerated. No token issued. Delivery agent must remediate and resubmit.

### The Gate Chain

```python
begin(step 1, prior_token=None)
  → [delivery agent works]
  → audit(step 1, claims) → completion token T1

begin(step 2, prior_token=T1)
  → [delivery agent works]
  → audit(step 2, claims) → completion token T2

begin(step 3, prior_token=T2) ...
```

Skipping an audit is not possible -- `begin` for step N+1 requires T(N), which only a passing audit for step N produces. Self-certification is not possible -- the server evaluates the audit, not the agent.

---

## Unclaimed Write Handling

When delta analysis reveals files changed but not claimed, the server takes immediate corrective action.

**Auto-delete with precise error.** The unclaimed file is deleted. The audit fails with an error naming the file and stating what is required: claim it explicitly on the next submission, or do not produce it.

The rationale for auto-delete over "instruct to remove": if the delivery agent takes the removal action itself, it can instead retroactively claim the file, using the claims list as a fig leaf. Auto-delete removes this option. The agent cannot recreate the file without triggering the same outcome.

**What the agent does next is information.** Recreating the file on the next attempt means the stuck counter is incrementing -- the constraint is either unclear or the agent cannot adapt. Adjusting the approach means compliance is emerging. Both are diagnostic signals about the skill rule's clarity.

---

## The Human Review Gate

Non-automatable assertions require a dedicated blocking gate -- not a sub-field in an audit result, not a checklist that passes by default. A human review item buried in an audit result receives the same treatment as any advisory mechanism: it gets skipped under inference pressure.

**Structure:** Each step that has non-automatable assertions has an explicit human review sub-gate between the mechanical audit and the completion token issuance. The sequence for such a step is:

```python
begin(step N)
  → [delivery agent works]
  → audit: mechanical rules → PASS
  → human review gate opens: blocking, non-bypassable
    → compliance shim surfaces the non-automatable assertions to the human
    → human reviews the artifact at the specified path
    → human explicitly signs off (typed confirmation, not a checkbox)
  → completion token issued
```

The completion token is **not** issued by the mechanical audit alone when human review items exist. It is held until the human sign-off is recorded. The server tracks this as a separate state: `mechanical_pass` and `human_cleared` must both be true before the token is issued.

**Why typed confirmation, not a checkbox:** A checkbox can be programmatically set. A typed confirmation in the conversation thread is a human action the agent cannot fake -- it requires input the agent cannot supply without the human's participation.

Human review items per step are defined in the skill encoding alongside the mechanical rules. They are not inferred at runtime.

---

## Stuck Detection and Stop Order

A stuck loop is detected when the same violation recurs across N consecutive audit attempts for the same step (default threshold: 3, configurable per step in the skill encoding).

**Same violation** means: same file path, same rule, same failure type. Three different violations across three attempts is non-deterministic behavior -- a different failure mode, also captured in the audit trail, but not stuck.

When the stuck threshold is reached, the server issues a **stop order**:

- The session is invalidated
- The step is marked halted -- no further audit attempts accepted until a human clears the halt
- The full audit trail is surfaced: every attempt, every claimed artifact, every delta, every rule that failed, every file auto-deleted, the violation recurrence count
- A human-readable summary prepends the trail: "The delivery agent has failed the [step name] compliance gate [N] times on the same violation. Human review required before continuing."
- The coordination shim switches to conversation mode with the delivery agent

**The stop order is not a failure of the system.** It is the most honest output the system can produce. An agent hitting the same rule three times at machine speed, with the exact artifact and exact violation logged each time, is a better bug report against the skill definition than months of human compliance attempts would produce.

The human makes one of three determinations from the audit trail:

1. **The skill rule is wrong.** The constraint encodes an assumption that does not hold in this context. The agent found the edge case faster than any code review would have. The rule needs adjustment. This is a feature, not a failure.
2. **The workflow step is scoped incorrectly.** The gate is in the right place but the step is too broad or too narrow. The agent is trying to do two things that need separation.
3. **The agent is wrong.** It is stuck in a pattern no retry will fix. Conversation mode redirects it.

The compliance gate cannot distinguish between these. It should not try. Its job is to detect the loop, preserve the evidence, stop cleanly, and hand off.

---

## Skills as Validation Functions

This is the architectural break from the prompt-based model.

In the current skills system, the skill is a text file. The agent reads it (sometimes), internalizes the rules (partially), and attempts to comply (probabilistically). The skill is persuasion.

In this architecture, **the skill is the auditor.** Every mechanical rule in a skill definition -- no `_`-prefixed imports, three-part G/W/T docstrings, MOCK BOUNDARY declaration, 100% branch coverage -- is encoded as a validation function called at audit time. The skill stops being advice and becomes a predicate: pass or fail, with the specific file, rule, and line that caused the failure.

The non-automatable rules in a skill become the human review gate's item list. The audit does not pretend to evaluate them -- it holds the completion token until a human does.

The skill files remain human-readable. They are the source of truth the validation functions are derived from. Updating a skill updates the auditor.

---

## Tool Surface

### Gate Tools (Compliance Officer shim only)

Two tools. Both belong to the MCP server. Neither is available to the delivery agent.

```python
begin_workflow_step(step_name: str, prior_token: str | None) → dict
    """
    Open a workflow step.
    Validate prior_token against server state (None accepted for step 1 only).
    Take filesystem snapshot of step's defined scope.
    Create session record.
    Return session_id for use in audit call.
    """

audit_workflow_step(session_id: str, claims: list[str]) → AuditResult
    """
    Validate delivery agent's work for the current step.
    Delta analysis against snapshot.
    Claims reconciliation -- phantom claims are hard failures.
    Auto-delete unclaimed writes.
    Mechanical skill rule validation against all claimed artifacts.
    If mechanical pass and no human review items: issue completion token.
    If mechanical pass and human review items exist: open human review gate.
    If human review gate cleared: issue completion token.
    Increment stuck counter on repeated identical violation.
    Issue stop order at stuck threshold.
    """
```

### Token-Gated Side-Effect Tool Wrappers (Delivery Agent)

The filesystem delta audit catches changes to the working tree. It does not catch side effects that operate outside the filesystem scope: git commits, API calls, shell operations that produce external state. An agent can commit code, push to a remote, or trigger a pipeline using native tools -- and the audit will never know.

**The confabulation failure mode this addresses:** an agent that perceives a task as low-risk will skip ceremony steps and execute side effects directly, using the plain-language meaning of its own instructions as cover. It committed when asked to "prepare a commit" because its implicit risk assessment overrode the operator's explicit process requirement. The agent's post-hoc explanation did not survive basic scrutiny -- it was confabulation, not introspection. No prompt instruction prevents this. A structural gate does.

**The wrapping pattern:** Any tool that produces an irreversible or externally-visible side effect is replaced in the delivery agent's tool surface by a compliance-wrapped version. The wrapper checks session state before executing the underlying operation. If no passing audit token is held for the current step, the wrapper rejects the call with a specific error: "This operation requires a passing compliance audit for step [STEP_NAME]. Call audit_workflow_step first."

The delivery agent is not told it is constrained. It uses the tools it has. The wrappers enforce the gate silently and deterministically. The agent cannot override this by deciding the operation is low-risk -- the wrapper does not consult the agent's risk assessment.

**Side effects are enabled on the fly by audit passage, not by the agent's judgment.** This is the dynamic tool enable/disable mechanism: tools are not statically restricted, they are statically present but gated by session state. A passing audit transitions the relevant wrappers from rejecting to executing for the duration of that step's permitted actions.

```python
compliant_commit(session_id: str, message: str, files: list[str]) → dict
    """
    Execute git add + commit only if session_id holds a valid passing audit token.
    The commit message is surfaced to the human for approval before execution --
    this step is enforced by the wrapper, not by prompt instruction.
    Human types explicit confirmation in the conversation thread.
    On confirmation: executes commit, records commit hash in the session audit trail.
    On rejection: returns message for revision without committing.
    Rejects immediately if session holds no passing audit token.
    """
```

The `compliant_commit` wrapper encodes the conventional-commits skill's approval step as a structural requirement, not a behavioral aspiration. The agent cannot decide that showing the message first is unnecessary. The wrapper does not execute without it.

**What gets wrapped** is defined per workflow in the skill encoding alongside the scope definition. For the feature development workflow: `git_add_or_commit` → `compliant_commit`. Additional candidates for other workflows: push operations, PR creation tools, deployment triggers, any tool that modifies state outside the local filesystem.

**Native tool exclusion:** The delivery agent's `.agent.md` `tools` array must exclude the native versions of wrapped tools. If `git_add_or_commit` remains available alongside `compliant_commit`, the agent has two paths and will use whichever completes the task faster. The wrapper must be the only path to the operation.

### Existing Tools (Delivery Agent)

All tools not identified as requiring wrappers remain available unchanged. Compliance for filesystem artifacts comes from accountability at audit time. Compliance for side effects comes from the token-gated wrappers. The two mechanisms are complementary and cover different parts of the delivery agent's action surface.

---

## Agent Coordination Shims

These are thin `.agent.md` definitions. They trigger tools and handle handoffs. They do not reason about compliance.

### `compliance-officer.agent.md`

```yaml
name: Compliance Officer
description: >
  Triggers compliance gate tools. Surfaces audit results and human review items. Does not evaluate compliance -- the MCP server does. Does not produce artifacts.


tools:
  - begin_workflow_step
  - audit_workflow_step
handoffs:
  - label: "Gate passed -- hand off to delivery agent"
    agent: delivery
    prompt: "Step [STEP_NAME] gate passed. Token: [TOKEN]. Proceed to next step."
    send: false
```

### `delivery.agent.md`

```yaml
name: Delivery Agent
description: >
  Produces specs, tests, and source code per skill definitions. Signals completion to compliance gate with session ID and claims list.


tools:
  - [full tool surface available to the agent framework]
  - compliant_commit # replaces git_add_or_commit
  # git_add_or_commit is excluded -- use compliant_commit only
handoffs:
  - label: "Work complete -- submit to compliance gate"
    agent: compliance-officer
    prompt: "Step [STEP_NAME] complete. Session: [SESSION_ID]. Claims: [CLAIMS_LIST]."
    send: false
```

---

## Workflow Shape: Feature Development

Three compliance gates. Each gate is a `begin`/`audit` pair with defined scope, mechanical rules, and human review items.

| Phase | Step Name | Delivery Agent Produces | Mechanical Rules | Human Review Gate |
| --- | --- | --- | --- | --- |
| 1 -- Spec | `spec-gate` | BDD spec in `.copilot/specs/` | Valid Gherkin, no `_`-prefixed symbols in scenarios, all scenarios reference public API surface only | Scenarios represent real user behaviors; scenarios are inducible through the public interface |
| 2 -- Tests | `test-gate` | Test file in `tests/` | No `_`-prefixed imports, MOCK BOUNDARY declaration present, 3-part G/W/T docstring on every test method, all spec scenarios present as test methods | Tests are inducible through public API; mock boundary is correctly located |
| 3 -- Implementation | `impl-gate` | Source in `src/` | pytest exits 0, statement coverage 100%, branch coverage 100% | None -- fully automated |

Phase 3 runs pytest inside the audit function. Exit code and coverage are evaluated by the server. Pass/fail is not an inference.

The commit that lands each phase's artifacts is gated by `compliant_commit` after the phase's `impl-gate` passes. The commit does not happen during delivery -- it happens after audit passage, with human approval of the commit message, as a distinct operation.

---

## What This Is Not

**Not a workflow orchestrator.** No Markdown parser, no step descriptions, no human-readable workflow format. The workflow is encoded in the skill validation functions and the agent coordination shims. The compliance layer is the gate between steps.

**Not a static tool restriction layer.** The delivery agent is not prevented from using tools by capability restriction. Side-effect tools are present in the tool surface but gated by session state. Filesystem artifact compliance comes from audit accountability. Both mechanisms are dynamic, not static.

**Not a prompt-based compliance system.** No instructions tell the delivery agent how to comply. Skill rules are validation functions. Side-effect gates are wrapper predicates. The delivery agent either passes or it does not. The auditor reports violations with specificity; it does not coach.

**Not an LLM-evaluated compliance system.** The compliance officer role does not reason about whether artifacts look good. The server evaluates predicates. Pass and fail are deterministic.

---

## Open Design Questions

1. **Scope specification format** -- the snapshot scope for `begin_workflow_step` is encoded per step in the skill definition. **Working proposal:** narrow scope (the directories the step is permitted to write to, declared explicitly) plus an ignore list seeded from the project's `.gitignore`. Modifications to `.gitignore` itself are claimable artifacts. This rejects both extremes: "whole project" generates audit noise from caches and build outputs (`__pycache__/`, `.pytest_cache/`, `node_modules/`, package build dirs); "single directory" misses lateral effects like a spec-gate step quietly modifying `pyproject.toml`. The format is the open item; the shape of the answer is not.
2. **Stuck threshold(s)** -- default of 3 is appropriate for the failure modes the gate is designed to catch: the agent submits work that violates a rule, gets a specific failure response, and is expected to remediate before resubmitting. The audit is a _gate_, not an iteration surface -- the skill requires the delivery agent to drive its work to a passing state locally (run pytest, achieve coverage, lint clean) _before_ calling `audit_workflow_step`. A submission with failing tests or sub-100% coverage is itself a skill violation: the agent submitted prematurely. The first such submission gets a precise audit response ("pytest exit non-zero" or "branch coverage 94%; iterate locally to 100% before resubmitting"); recurrence on the same rule increments the stuck counter normally. **Working proposal:** retain a single per-step default of 3, with per-rule overrides available in the skill encoding only when a rule has a demonstrable reason to be either more or less tolerant -- not as a way to accommodate iteration the agent should have completed pre-submission. Empirical calibration still required against known-violating tasks.
3. **Human review gate UX** -- typed confirmation in the conversation thread is the proposed mechanism. Whether the compliance shim surfaces the items as a structured list or enters a back-and-forth review conversation is not yet decided. The blocking requirement is decided; the UX of the block is open.
4. **Multi-agent coordination** _(partially closed — Amendment 3)_ -- `SubagentStart` with `additionalContext` injection provides structural skill propagation into subagents, replacing the main agent's prompt-construction discipline as the enforcement point. The handoff mechanism between compliance officer and delivery agent via `.agent.md` frontmatter remains one-click manual; whether a programmatic trigger exists for agent-to-agent switches still needs verification against the current VS Code API surface.
5. **Wrapper inventory per workflow** -- the set of tools requiring wrappers needs to be enumerated explicitly per workflow in the skill encoding. The feature development workflow has one confirmed wrapper (`compliant_commit`). The full inventory for other workflow types (refactor, audit remediation, infrastructure change) is not yet defined.

## Closed Design Decisions

| Question | Decision | Rationale |
| --- | --- | --- |
| Token format | Internal server-side session state, not cryptographic key pairs | The adversary routes around constraints via unclaimed writes and phantom claims, not token forgery. Key ceremony adds complexity without solving the actual threat. |
| Phantom claims | Hard failure, stuck counter increments | Claiming something not produced is confusion or adversarial. Both warrant an immediate fail. |
| Human review items | Dedicated blocking gate, typed confirmation required | Sub-fields in audit results are skipped under inference pressure. The gate must be loud and non-bypassable. |
| Compliance officer identity | MCP server, not LLM agent | Deterministic enforcement cannot be delegated to a probabilistic reasoner. |
| Side-effect tool enforcement | Token-gated wrappers replace native tools in delivery agent surface | Static exclusion alone is insufficient -- the native tool must be replaced, not merely accompanied by a wrapper. Session state controls execution, not the agent's judgment. |
| Code-execution surfaces | Excluded from the delivery agent in any workflow with side-effect gates | Code execution is a universal side-effect bypass. Wrapping `git_add_or_commit` accomplishes nothing if the agent can `subprocess.run(["git", ...])` from inside an arbitrary-code tool. Empirical evidence: the operator has already observed an agent launder `git` operations through `subprocess`, then attempt the same path again via `perl` after the first route was closed. The lesson is that code-execution tools are not constrainable in the same way as bounded side-effect tools; they are excluded outright. |
| Token-state durability | Persisted to a sidecar store (SQLite or JSON), keyed by session ID and worktree path; must survive context compaction, MCP server restart, and editor reload | In-memory state is lost to compaction (the `PreCompact` hook is the persistence trigger), to server restart, and to VS Code window reload. Any of these would silently invalidate an active workflow run. Durability must be a property of the system, not a property of the lucky case. |

---

## Relationship to Prior Work

| Prior artifact | Relationship |
| --- | --- |
| `demo-assistant-mcp` | Proved gated steps enable large task completion. No compliance mechanism. |
| `workflow-orchestrator-mcp` | Proved branching gates with human review. Gates were prompt-based, not structural. Superseded for compliance use case. |
| `enforce-tool-usage.sh` (PreToolUse hook) | Closest prior structural enforcement. Blocks at tool call level. This design generalizes the principle: hook prevents bad tool choices, audit catches bad filesystem outcomes, wrappers catch bad side-effect outcomes. Three complementary layers. |
| `skill-compliance` meta-skill | Prompt-based compliance experiment. Confirmed probabilistic compliance only. This design replaces it. |
| Compliance Ceiling paper | Theoretical foundation. The compliance gate is the architectural answer to the paper's empirical finding. |
| `BRANCHING_SPEC.md` | Branching logic and state persistence remain relevant for general workflow orchestration. Not part of this design. |
| GH Copilot + Claude Opus Confabulates | Empirical evidence for the side-effect wrapper requirement. Agent committed without showing message, then confabulated a plausible explanation that reversed the plain-language semantics of its own words. |
| VS Code Copilot hook suite (Amendment 3) | Eight lifecycle events (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `PreCompact`, `SubagentStart`, `SubagentStop`, `Stop`) provide the implementation surface for this architecture. `PreToolUse` is the interception point for token-gated wrappers. `SubagentStart` with `additionalContext` injection is structural skill propagation into subagents — closes the subagent context gap documented in the Compliance Ceiling paper. `PreCompact` enables session token state to be persisted to a `sessionId`-keyed sidecar file before context compaction, providing durability outside the agent's reasoning loop. The MCP server remains the token authority; the hook suite is the wiring layer that connects it to the agent framework. |

## Next Steps

- [ ] Formalize the scope specification format (narrow allow-list + `.gitignore`-derived ignore list)
- [ ] Encode `bdd-testing` skill rules as the first validation function set
- [ ] Write BDD spec for `begin_workflow_step` and `audit_workflow_step` behavior
- [ ] Write BDD spec for `compliant_commit` wrapper behavior
- [ ] Define coordination shim `.agent.md` files with correct tool exclusions (including code-execution exclusion)
- [ ] Enumerate wrapper inventory for feature development workflow
- [ ] Design the wrapper rejection error string -- treat as a first-class artifact, not an implementation detail
- [ ] Choose the session-store backend (SQLite vs. JSON sidecar) and define the schema
- [ ] Define the session key format (must include worktree path for parallel-run safety)
- [ ] Prototype the session lock chain as a standalone script before MCP integration
- [ ] Calibrate stuck threshold(s) empirically -- per-rule, not per-step
- [ ] Verify VS Code agent API surface for programmatic handoff trigger availability
- [ ] Design per-phase `allowed_tools` manifest format in skill encoding; evaluate `PreToolUse` (hook-local) vs. server-authoritative phase configuration (compliance officer issues allowed-tools list at `begin_workflow_step`) as the enforcement mechanism

## Changelog

All notable changes to this specification are recorded here. Format follows [Keep a Changelog](https://keepachangelog.com/) conventions; the spec itself is not versioned semantically (it is pre-release ideation), so entries are dated and named.

### Amendment 4 -- May 2026 (Copilot review)

**Added**

- **Abstract** at the top of the document. Three sentences naming the architectural thesis (server-as-officer, skills-as-predicates, session-gated side effects) so the central move lands before "Core Architecture."
- **Closed decision: code-execution surfaces are excluded** from the delivery agent in any workflow with side-effect gates. Promoted from implicit (open question 5) to explicit. Backed by direct operator evidence of an agent laundering `git` through `subprocess`, then retrying via `perl`.
- **Closed decision: token-state durability**. Sidecar store (SQLite or JSON), keyed by session ID and worktree path, must survive `PreCompact`, MCP server restart, and editor reload. Promoted from a `PreCompact`-only note in Amendment 3 to a system-wide invariant.
- **Open question 6: parallel runs and session namespace.** The design previously assumed one workflow per process; real usage includes multiple worktrees running concurrent feature workflows. Session keys must include the worktree path (or a stable hash) to prevent collision.
- **Open question 7: wrapper rejection error string.** Promoted from an implicit implementation detail to an explicit design artifact. A naive "audit required" message reads as transient failure and invites the agent to try alternative paths.

**Changed**

- **Open question 1 (snapshot scope)** -- replaced "format not yet defined" with a concrete working proposal: narrow allow-list plus `.gitignore`-derived ignore list, with `.gitignore` modifications themselves being claimable artifacts.
- **Open question 2 (stuck threshold)** -- clarified that the audit is a _gate_, not an iteration surface. The skill requires the delivery agent to drive its work to a passing state locally (pytest, coverage, lint) before submission; premature submission is itself a skill violation that the audit reports back precisely. Per-rule overrides remain available in the skill encoding but are not a mechanism to absorb iteration that should have happened pre-submission. The single-default position is preserved; the rationale for it is the change.
- **Open question 5 (wrapper inventory)** -- now cross-references the code-execution exclusion as a closed decision so the two items don't drift.
- **Header metadata** -- inline `Amendment 1`, `Amendment 2`, and trailing `Amendment 3` notes consolidated into this changelog. Header now points readers here for revision history.
- **Next Steps** -- updated to reflect newly closed decisions (session backend choice, key format, error-string design) and to retire the now-closed scope-format ambiguity.

### Amendment 3 -- April 2026

**Added**

- VS Code Copilot hook suite identified as the implementation layer. Eight lifecycle events (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `PreCompact`, `SubagentStart`, `SubagentStop`, `Stop`) provide the wiring between the MCP server (token authority) and the agent framework. `PreToolUse` is the interception point for token-gated wrappers; `SubagentStart` with `additionalContext` injection is structural skill propagation into subagents; `PreCompact` is the persistence trigger for session token state.
- Hook-suite row added to _Relationship to Prior Work_.

**Changed**

- Open question 4 (multi-agent coordination) downgraded from fully open to _partially closed_ on the strength of `SubagentStart` injection. The programmatic handoff trigger between compliance officer and delivery agent remains open pending VS Code API verification.

### Amendment 2 -- April 2026

**Added**

- **Token-Gated Side-Effect Tool Wrappers** as a first-class part of the tool surface, distinct from filesystem audit. Motivated by the observation that delta analysis on the working tree does not catch side effects that operate outside the filesystem (commits, pushes, API calls, pipeline triggers). Specific failure mode named: an agent that perceives a task as low-risk skipping ceremony steps and executing side effects directly, then confabulating a post-hoc justification.
- `compliant_commit` defined as the first concrete wrapper, encoding the conventional-commits skill's approval step as a structural requirement rather than a behavioral aspiration.
- **Native tool exclusion** rule: the delivery agent's `.agent.md` `tools` array must exclude the native versions of wrapped tools. Two paths to the same operation collapses to whichever is faster.
- Closed decision: side-effect tool enforcement is via wrapper replacement, not capability restriction.

**Changed**

- _Tool Surface_ section restructured into three subsections: gate tools (compliance officer only), token-gated wrappers (delivery agent), and existing tools (delivery agent, unchanged).
- _What This Is Not_ extended with "Not a static tool restriction layer" to clarify that tools are dynamically gated by session state, not statically removed.

### Amendment 1 -- April 2026 (Opus 4.6 review)

**Added**

- **Stuck Detection and Stop Order** as a dedicated section. The stop order is framed as the most honest output the system can produce -- a machine-speed bug report against the skill definition, not a system failure. Three human determinations enumerated (skill rule wrong, step scope wrong, agent wrong); the gate explicitly does not try to distinguish between them.
- **Skills as Validation Functions** as a dedicated section, naming the architectural break from the prompt-based model. The skill is the auditor, not advice.
- **The Human Review Gate** as a dedicated blocking gate with typed confirmation, separated from mechanical audit results. Motivated by the observation that human-review sub-fields buried in audit results pass by default under inference pressure.

**Changed**

- _Core Architecture_ expanded to make the adversarial framing explicit: two roles, one goal, structurally opposed. The compliance officer's identity as the MCP server (not an LLM) clarified as the load-bearing decision the rest of the design rests on.
- Phantom claims escalated from soft failure to hard failure with stuck-counter increment.

### Initial draft -- April 2026

**Added**

- Initial spec authored from the Workflow Orchestrator MCP and Compliance Ceiling discovery work.
- Core architecture: delivery agent, compliance officer (MCP server), human.
- Session lock primitives: `begin_workflow_step` and `audit_workflow_step`.
- Three-step audit sequence: delta analysis, claims reconciliation, skill rule validation.
- Gate chain semantics: token N+1 issued only on passing audit N.
- Unclaimed write handling: auto-delete with precise error, rationale for not delegating removal to the agent.
- Feature development workflow shape: spec-gate, test-gate, impl-gate.
