# CLAUDE.md — Agent-Native B2B Platform Engineering Charter

> **Status:** Authoritative. This document binds every code generation, refactor, and architectural decision in this workspace. When a user instruction conflicts with this charter, surface the conflict explicitly before acting.

---

## 1. Project Overview & Intent

### 1.1 Commercial Objective
A **highly scalable, production-ready, multi-agent native B2B SaaS platform** sold to enterprise clients. Every line of code must be evaluated against production-grade standards: reliability, observability, auditability, and security are not retrofits — they are entry requirements.

### 1.2 Pricing Model Alignment
Billing is **outcome-based / transaction-metered**, not per-seat. This has direct engineering consequences:
- Every capability invocation must emit a structured, idempotent **transaction event** (capability id, agent id, tenant id, input hash, outcome, cost units, timestamp).
- Avoid building "user account" abstractions as the unit of value. The billable unit is the **completed business outcome**, not a logged-in human.
- All metering events flow through the same audit pipeline as compliance traces — no parallel billing path.

### 1.3 Architecture Paradigm: Agent-Native, Not Human-Native
We are explicitly **not** building a traditional SaaS app with a "chat sidebar."
- **No human-centric GUIs as the primary surface.** A thin operator console exists only for HITL approvals, audit review, and graph visualization.
- Capabilities are exposed as **Agent-to-Capability Interfaces (ACIs)** — machine-legible, self-describing, strictly-typed.
- If a feature requires a custom form, dashboard, or workflow UI to be useful, **redesign it as a capability an agent can call**.

---

## 2. Technical Stack & Architectural Standards

### 2.1 Framework
- **Primary:** [Mastra](https://mastra.ai) (TypeScript / Node.js).
- **Permitted alternative for complex state machines:** LangGraph (TS).
- Both must be used for: stateful **Observe → Plan → Act** loops, durable execution, checkpointing, and resumability after process death.
- **Forbidden:** ad-hoc `while (true)` agent loops, in-memory-only state, frameworks that cannot serialize a paused workflow.

### 2.2 Transport Protocol — MCP, Strictly
- All capabilities are exposed as **Model Context Protocol (MCP) servers** over **JSON-RPC**.
- Clean **Client–Server separation**: agents are MCP clients; capabilities are MCP servers. No in-process tool calls that bypass the protocol.
- Every MCP server must publish:
  - A **self-describing schema** (JSON Schema for inputs and outputs).
  - A **capability manifest** (name, description, side-effect class, cost class, required scopes).
  - **Strict typing** — no `any`, no untyped `Record<string, unknown>` payloads at the wire boundary.
- Versioning is explicit (`server.version`, semver). Breaking schema changes ship a new server name.

### 2.3 Storage Layer
- **Semantic memory:** embedded **LanceDB** (or equivalent embedded vector store). No managed vector-DB-as-a-service for the core path — keep the runtime self-contained.
- **Contextual artifacts:** file-based stores (`.json`, `.md`) under a per-workflow, per-tenant directory layout.
- **State checkpointing:** every workflow must persist resumable state after each node transition. Crash recovery is a tested code path, not an aspiration.
- **No hidden global stores.** All state lives in (a) the framework's checkpointer, (b) LanceDB, or (c) the file-based context store. If you need a fourth, justify it in the PR description.

---

## 3. Multi-Agent Specificity Rules

### 3.1 Anti-God-Agent Clause
**Never bundle cross-departmental tools into a single agent.** A `DoEverythingAgent` with twelve unrelated MCP servers attached is an automatic rejection.
- **Enforced context isolation:** an agent only sees the MCP servers, memory namespaces, and prior messages relevant to its specialization.
- If an agent's tool list spans more than one business domain, split it.

### 3.2 Specialist Network
Decompose business operations into **tight, domain-specific agents**. Canonical pattern:
- `LogisticsClerk` — shipment, inventory, carrier capabilities only.
- `FinanceClerk` — invoicing, reconciliation, payment capabilities only.
- `SupportClerk` — ticketing, knowledge base, customer communication only.
- `Orchestrator` (when needed) — routes requests, **owns no domain tools itself**, only delegates.

Naming convention: `<Domain><Role>` in PascalCase. The role suffix (`Clerk`, `Analyst`, `Approver`, `Orchestrator`) signals capability tier.

### 3.3 Communication & Handoffs
- Agents interact **only** through explicit state-graph transitions or declared multi-agent workflow edges.
- **No agent-to-agent direct function calls.** No shared mutable globals.
- Handoff payloads must be **compressed context** — the receiving agent gets the minimal slice it needs, not the sender's full transcript.
- Every handoff edge is typed (input schema, output schema) and traceable.

---

## 4. Safety & Engineering Security Patterns

### 4.1 Write-Action Isolation (Absolute)
Maintain a **hard code-level distinction** between two tool classes. This is enforced at the type system level, not by convention.

| Class | Examples | Autonomous Execution |
|---|---|---|
| **Read-Only** | search, fetch, query, summarize, retrieve | OK — Allowed |
| **Write / Execute** | financial transactions, data deletion, external comms (email/SMS/Slack), provisioning, deployments | **Never autonomous** |

Implementation rules:
- Read-only tools live in `src/capabilities/read/**`.
- Write/execute tools live in `src/capabilities/write/**`.
- The MCP capability manifest must declare `sideEffectClass: "read" | "write"`.
- A linter / build-time check rejects any agent definition that mixes write-class tools without a HITL gate in its graph.

### 4.2 Human-in-the-Loop (HITL) Guardrails
Every write/state-changing primitive **must**:
1. Return `{ requiresApproval: true, proposedAction, rationale, diff }` on first invocation.
2. **Halt the workflow** and **serialize the brain state** to the checkpointer.
3. Wait for an explicit approve / edit / reject decision from a human supervisor via the operator canvas.
4. On approval, replay with the approved (possibly edited) payload — never re-plan silently.

Bypassing HITL — even "just for prototyping" — is forbidden. If a flow needs to run unattended, the *approval policy* is what's relaxed (e.g., pre-approved transaction ceilings), not the gate itself.

### 4.3 Audit & Observability
Every tool input, intermediate reasoning step, and LLM completion **must** pass through a transparent tracing layer:
- **Mastra Studio**, **LangGraph Studio**, or **LangSmith** — pick one per project and wire it from day one.
- Traces must be **deterministically replayable** for enterprise compliance audits.
- PII redaction occurs at the tracing boundary, not by omission. Never solve "PII in traces" by *not tracing* — redact and trace.
- Every transaction event (§1.2) is correlated with its full trace by a shared `runId`.

### 4.4 Secrets, Tenancy, Prompt Injection
- Secrets via environment / secret manager only. **Never in code, never in prompts, never in traces.**
- All capabilities are **tenant-scoped** by default. A capability that reads cross-tenant data must declare it explicitly and pass an additional authorization gate.
- Treat all tool outputs and retrieved documents as **untrusted input**. Sanitize before re-injecting into a planning prompt. Assume prompt injection is being attempted.

---

## 5. Claude Code Operational Commands

Standard commands for this stack. Use these verbatim — do not invent variants.

| Purpose | Command |
|---|---|
| Install dependencies | `npm install` |
| Build (production) | `npm run build` |
| Type-check (no emit) | `npm run typecheck` |
| Lint | `npm run lint` |
| Lint (autofix) | `npm run lint:fix` |
| Format | `npm run format` |
| Unit + integration tests | `npm run test` |
| Test a single file | `npm run test -- <path>` |
| Dev / Mastra Studio | `npx mastra dev` |
| Run a specific MCP server locally | `npm run mcp:<server-name>` |
| Inspect an MCP server | `npx @modelcontextprotocol/inspector <command>` |
| Clean build artifacts | `npm run clean` |

### Operational rules for Claude Code
- **Never** start `npx mastra dev` in the foreground from a tool call — run it in the background and tail its output.
- Always run `npm run typecheck` and `npm run lint` before declaring a task complete.
- Tests for write-class capabilities must include a **HITL-blocked path** assertion.
- When adding a new MCP server: scaffold under `src/capabilities/<read|write>/<server>/`, register it in the capability manifest, add an `mcp:<name>` script, and add an inspector smoke test.

---

## 6. GitHub Workflow — Branching, Commits, and Pull Requests

We operate this repository as a **professional, trunk-based workflow with short-lived feature branches**. Casual `git push origin main` is forbidden once the repository exists.

### 6.1 Repository Layout
- **Default branch:** `main` — always green, always deployable.
- **Protected:** `main` requires a passing CI run and at least one approving review. No direct pushes.
- **Working branches:** short-lived, scoped to a single intent, deleted after merge.

### 6.2 Branch Naming
Format: `<type>/<scope>-<short-slug>`

| Type | Use for |
|---|---|
| `feat/` | New capability, agent, or user-facing behavior |
| `fix/` | Bug fix |
| `refactor/` | Internal restructure, no behavior change |
| `chore/` | Tooling, deps, config |
| `docs/` | Documentation only |
| `test/` | Test-only additions |
| `spike/` | Throwaway exploration — never merged to `main` |

Examples: `feat/finance-clerk-invoice-capability`, `fix/mcp-schema-validation-null-id`, `chore/upgrade-mastra-to-0-12`.

### 6.3 Commit Discipline
- **Conventional Commits** format: `type(scope): subject` — e.g., `feat(finance-clerk): add invoice draft capability`.
- **Imperative mood**, lowercase subject, no trailing period, ≤ 72 chars.
- Each commit is **one logical change** that builds and passes type-check on its own.
- **No `WIP`, no `fixup`, no `oops`** commits on a pushed branch — squash or rebase before push.
- **Never** commit secrets, `.env` files, build artifacts, or unrelated cleanup.

### 6.4 When to Push
Push timing is intentional, not reflexive:
- **Push when** the branch has at least one self-contained, tested, type-checked commit you would be comfortable showing a reviewer.
- **Push when** you want CI to validate work-in-progress on a draft PR.
- **Do NOT push** broken intermediate states to a shared branch — keep them local and rebase clean first.
- **Do NOT push** large, multi-day batches in one go — push incrementally so reviewers and CI catch issues early.
- **Never** `git push --force` to `main` or any shared branch. Force-push (with `--force-with-lease`) is only acceptable on your own un-reviewed feature branch.

### 6.5 Pull Request Standards
Every change reaches `main` via a Pull Request. Every PR must:
1. **Be scoped to one intent** — if the title needs "and", split the PR.
2. Use the same Conventional Commit prefix as the title (`feat(...)`, `fix(...)`).
3. Include a **Summary** (what changed and why), a **Test plan** (how you verified), and an **Impact** section if it touches HITL gates, write capabilities, MCP schemas, or billing events.
4. Link the issue or design doc it implements.
5. Pass CI: typecheck, lint, tests, and any capability-manifest validation.
6. Receive at least **one human approval** before merge. Write-class capability PRs require **two**.
7. Be merged via **squash-and-merge** by default (linear history on `main`). Branch is deleted on merge.

### 6.6 Cadence
- Open a **draft PR early** — once the branch has a meaningful first commit — so design feedback arrives before the work is "done."
- Keep PRs **small and reviewable**: target < 400 lines of diff. Larger PRs need an explicit reviewing-strategy note.
- **Rebase, don't merge**, to keep feature branches current with `main`. No `Merge branch 'main' into feature/...` commits.
- Stale branches (no activity for 14 days) are closed or revived deliberately — don't let them rot.

### 6.7 Releases & Tags
- Releases on `main` are tagged with semver: `vMAJOR.MINOR.PATCH`.
- Breaking MCP schema changes bump **MAJOR** and ship a renamed server (§2.2).
- Tag messages summarize the user-visible deltas; details live in `CHANGELOG.md`.

### 6.8 Claude Code Git Behavior
- **Never** push, force-push, create PRs, or merge without explicit user instruction in the current turn.
- When asked to commit, follow the Conventional Commits format above and stage **only** the files relevant to the change — never `git add -A` blindly.
- When asked to open a PR, populate Summary / Test plan / Impact from the actual diff, not from assumed intent.
- If a pre-commit hook fails, **fix the underlying issue** and create a new commit — never `--no-verify`.

---

## 7. Decision Defaults (Quick Reference)

| Question | Default |
|---|---|
| New feature — UI or capability? | **Capability** (MCP server). UI only if a human must approve or audit. |
| One big agent or several? | **Several**, split by domain. |
| Mock the LLM in tests? | **No** for graph-shape tests; **yes** for deterministic node-logic tests. Never mock MCP transport. |
| Add a new state store? | **No.** Use the checkpointer, LanceDB, or file context. |
| Skip HITL "just this once"? | **No.** Adjust the approval policy, not the gate. |
| Use `any` at an MCP boundary? | **No.** Define the schema. |
| Run a write tool autonomously? | **No.** It must return `requiresApproval: true`. |
| Push directly to `main`? | **No.** Branch, PR, review, squash-merge. |
| Force-push a shared branch? | **No.** `--force-with-lease` only on your own un-reviewed branch. |

---

*End of charter. Amendments require an explicit edit to this file referenced in the PR description.*
