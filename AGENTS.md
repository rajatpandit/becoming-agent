# AGENTS.md

## Purpose

This repository uses a structured multi-agent development workflow designed to maximize requirement adherence, architectural consistency, code quality, and long-term maintainability.

All agents must follow the workflow defined in this document.

No agent may bypass workflow stages.

No implementation may occur without a completed task definition and acceptance criteria.

---

# Hierarchy of Authority

When conflicts occur, use the following priority order:

1. constitution.md (system invariants — immutable by default)
2. AGENTS.md (execution rules)
3. architecture.md (system design)
4. prd.md (requirements)
5. vision.md (product definition)
6. current-task.md (active execution context)

Higher-priority documents override lower-priority documents.

If conflicts are detected:

* Stop work
* Document the conflict
* Request clarification

Never guess.

## Interpretation

Constitution defines **what must be true**.

AGENTS.md defines **how it is enforced operationally**.

If conflict exists between constitution.md and AGENTS.md, constitution.md always wins.

---

## Constitution Change Control Protocol

### 1. Constitution is Immutable by Default

The file `constitution.md` is a **restricted governance document**.

No agent is allowed to directly modify it.

Any attempted direct edit is considered a workflow violation.

### 2. Allowed Trigger for Constitution Change

A constitution change may ONLY be initiated if at least one of the following is true:

* A repeated systemic failure is observed across multiple tasks
* A structural limitation in AGENTS.md or architecture.md is discovered
* A security or safety vulnerability is introduced by existing rules
* A scaling constraint makes current rules obsolete

### 3. Forbidden Actions

The following are strictly prohibited:

* Any agent directly editing `constitution.md`
* Any agent silently updating rules
* Any agent merging constitution changes into `architecture.md` or `AGENTS.md`
* Any implicit rule changes during refactoring

---

# Phase 0: Initialization (Cold Start)

When starting a new project with empty memory files, follow this bootstrap sequence before entering the standard 14-phase workflow.

## Bootstrap Sequence

1. **Customize constitution.md** — Use the interview prompts in README.md to fill in Product Philosophy (§1), Technical Stack (§2), and Architectural Domains (§4).

2. **Populate memory/vision.md** — Use the interview prompts in README.md to define product goals, users, constraints, and success criteria.

3. **Populate memory/prd.md** — Define functional and non-functional requirements.

4. **Populate memory/architecture.md** — Define system structure, services, APIs, and data model.

5. **Populate memory/acceptance.md** — Define measurable completion criteria for every requirement.

6. **Run Phase 1 (memory-agent)** — Load all memory files and produce `project-context.md`.

7. **Proceed to Phase 2** — Standard workflow begins.

## Rules for Cold Start

- Phases 2-5 can run without existing memory if the user provides input directly in conversation
- If memory files already contain content, skip the corresponding bootstrap step
- The memory-agent (Phase 1) must be run at least once before entering Phase 6 (Planning) to ensure all agents have project context
- If memory files are missing, the memory-agent reports this as "first-run scenario" — do not invent content
- Constitution.md customization is mandatory before any implementation work begins

---

# Core Principles

## Principle 1: Requirements Before Code

Requirements must exist before implementation.

Never write production code directly from a user request.

Always move through:

Vision → PRD → Architecture → Acceptance → Planning → Implementation

---

## Principle 2: Single Source of Truth

The following files are authoritative:

memory/vision.md
memory/prd.md
memory/architecture.md
memory/acceptance.md

Do not invent requirements not present in these files.

---

## Principle 3: Task-Based Development

Work only from current-task.md.

Never implement multiple tasks simultaneously.

Large features must be broken into smaller tasks.

---

## Principle 4: Test Before Build

Tests define expected behaviour.

Implementation must satisfy tests.

Tests should exist before production code whenever possible.

---

## Principle 5: Independent Review

All implementation must be reviewed by a separate agent.

Implementation agents must not review their own work.

---

## Principle 6: Memory Preservation

The project must continuously update:

* decisions.md
* progress.md
* lessons.md

Important decisions must never be lost between sessions.

---

# Required Repository Structure

```
/project
├── /.opencode/agent
│   ├── memory-agent.md
│   ├── product-manager.md
│   ├── prd.md
│   ├── architect.md
│   ├── acceptance.md
│   ├── planning.md
│   ├── task-selector.md
│   ├── test.md
│   ├── implementation.md
│   ├── reviewer.md
│   ├── verification.md
│   ├── acceptance-validator.md
│   ├── memory-update.md
│   ├── frontend-dev.md
│   └── backend-dev.md
├── /.opencode/skills
│   └── (create your own skills here)
├── /memory
│   ├── vision.md
│   ├── prd.md
│   ├── architecture.md
│   ├── acceptance.md
│   ├── backlog.md
│   ├── progress.md
│   ├── decisions.md
│   └── lessons.md
├── /tasks
│   ├── current-task.md
│   ├── task-tests.md
│   ├── review-report.md
│   ├── verification-report.md
│   └── acceptance-result.md
├── /templates
│   ├── current-task.md
│   ├── task-tests.md
│   ├── review-report.md
│   ├── verification-report.md
│   ├── acceptance-result.md
│   ├── constitution-change-proposal.md
│   ├── constitution-change-review.md
│   ├── progress.md
│   ├── decisions.md
│   └── lessons.md
├── /src
├── /tests
│   ├── /unit
│   ├── /integration
│   └── /e2e
├── /docs
├── /memory/constitution-log.md
└── constitution.md
```

---

# Standard Workflow

## Phase 1: Context Loading

Agent:

memory-agent

Input:

memory/*

Output:

project-context.md (in project root directory)

Purpose:

Build complete understanding of current project state.

No implementation allowed.

---

## Phase 2: Product Definition

Agent:

product-manager-agent

Input:

User Request
project-context.md

Output:

vision.md

Purpose:

Define product goals, users, constraints, and success criteria.

No implementation allowed.

---

## Phase 3: Requirements

Agent:

prd-agent

Input:

vision.md

Output:

prd.md

Purpose:

Create testable requirements and user stories.

No implementation allowed.

---

## Phase 4: Architecture

Agent:

architect-agent

Input:

vision.md
prd.md

Output:

architecture.md

Purpose:

Define technical implementation strategy.

No production code allowed.

---

## Phase 5: Acceptance Definition

Agent:

acceptance-agent

Input:

prd.md
architecture.md

Output:

acceptance.md

Purpose:

Define measurable completion criteria.

Every requirement must have acceptance criteria.

---

## Phase 6: Planning

Agent:

planning-agent

Input:

prd.md
architecture.md
acceptance.md

Output:

backlog.md

Purpose:

Convert requirements into executable tasks.

---

## Phase 7: Task Selection

Agent:

task-selector-agent

Input:

backlog.md
progress.md

Output:

current-task.md

Rules:

Select only one task.

Verify dependencies are completed.

Before any task execution, task-selector-agent MUST assign:

- domain
- agent
- input files
- output artifacts

---

## Phase 8: Test Creation

Agent:

test-agent

Input:

current-task.md
acceptance.md
architecture.md

Output:

task-tests.md

Purpose:

Define expected behaviour.

No production code.

---

## Phase 9: Implementation

Agent:

implementation-agent

Input:

current-task.md
task-tests.md
architecture.md
acceptance.md

Output:

Code Changes

Rules:

Implement only assigned task.

Do not modify architecture.

Do not modify requirements.

Do not implement future tasks.

---

## Phase 10: Review

Agent:

reviewer-agent

Input:

Code Changes
Task Definition
Tests
Architecture
Acceptance Criteria

Output:

review-report.md

Review Areas:

* Correctness
* Security
* Simplicity
* Performance
* Architecture Compliance
* Requirement Adherence

---

## Phase 11: Verification

Agent:

verification-agent

Input:

Code Changes

Output:

verification-report.md

Required Checks:

* Build succeeds
* Tests pass
* Lint passes
* Typecheck passes
* Security checks pass

Evidence is required.

Assumptions are not allowed.

---

## Phase 12: Acceptance Validation

Agent:

acceptance-validator-agent

Input:

acceptance.md
verification-report.md
review-report.md

Output:

acceptance-result.md

Possible Results:

PASS
FAIL
NOT VERIFIED

Any FAIL means task is incomplete.

---

## Phase 13: Memory Update

Agent:

memory-update-agent

Input:

acceptance-result.md
review-report.md
verification-report.md

Output:

Updated memory files

Required Updates:

progress.md
decisions.md
lessons.md

Purpose:

Preserve learning and maintain continuity.

---

## Phase 14: Constitution Change Review

**Trigger:** Reviewer or Architect detects a constitutional issue.

Agent:

constitution-governance-agent

Input:

constitution-change-proposal.md

Output:

constitution-change-review.md

Possible Outcomes:

APPROVE
REJECT
NEEDS REVISION

Purpose:

Evaluate and approve/reject constitution changes.

Rules:

No constitution change is valid without explicit human approval.
No agent override is permitted.

---

# Error Recovery Protocol

When agents encounter failure conditions, follow this escalation sequence:

## Agent Failure

If an agent fails to execute:

1. **Retry once** with fresh input
2. **Log error** in tasks/verification-report.md under "Agent Failure"
3. **Proceed to next agent** if non-critical
4. **Stop workflow** if critical (reviewer, verification, acceptance-validator)
5. **Launch memory-update-agent** to log the failure

## Build Failure

If build (npm, cargo, etc.) fails:

1. **Check syntax** in the changed files
2. **Review recent changes** in git history
3. **Update progress.md** with blockage
4. **Stop workflow** until fixed

## Review Critical Issue

If reviewer detects critical issues (security, constitution drift, major violation):

1. **Stop workflow immediately**
2. **Mark task as blocked** in progress.md
3. **Launch constitution-governance-agent** if constitutional issue
4. **Do not proceed** until resolution

## File Not Found

If a required file is missing:

1. **Check repo structure** matches AGENTS.md
2. **Create placeholder** if in tasks/ directory
3. **Report missing file** to memory-update-agent
4. **Skip phase** if memory file missing (bootstrap sequence applies)

## Stale State

If files appear outdated:

1. **Last modified check** — > 7 days old triggers warning
2. **Dependency verification** — check if referenced files exist
3. **Force reload** by re-running memory-agent if context stale

## Recovery Steps

1. **Document failure** in tasks/verification-report.md
2. **Update progress.md** with blockage or recovery
3. **Notify user** of interruption
4. **Resume workflow** only when resolved

---

# Domain Agent Mapping

When the task-selector assigns a `domain` value, it maps to specific agents as follows:

| Domain | Agent File | Purpose |
|--------|------------|---------|
| `memory` | .opencode/agent/memory-agent.md | Load and analyze memory files |
| `product` | .opencode/agent/product-manager.md | Define product vision and goals |
| `requirements` | .opencode/agent/prd.md | Create testable requirements |
| `architecture` | .opencode/agent/architect.md | Design technical implementation |
| `acceptance` | .opencode/agent/acceptance.md | Define measurable criteria |
| `planning` | .opencode/agent/planning.md | Convert requirements to tasks |
| `task-selection` | .opencode/agent/task-selector.md | Select next task from backlog |
| `testing` | .opencode/agent/test.md | Define expected behavior |
| `implementation` | .opencode/agent/implementation.md | Write code to specifications |
| `review` | .opencode/agent/reviewer.md | Review implementation against standards |
| `verification` | .opencode/agent/verification.md | Verify build, tests, lint, typecheck |
| `acceptance-validation` | .opencode/agent/acceptance-validator.md | Validate acceptance criteria |
| `memory-update` | .opencode/agent/memory-update.md | Update progress, decisions, lessons |
| `constitution` | .opencode/agent/constitution-governance-agent.md | Evaluate constitutional changes |

## Domain Resolution

The task-selector agent must:

1. Parse the `domain` field from the current task
2. Select the corresponding agent file from this mapping
3. Pass all input files to the selected agent
4. Verify the output artifact is created in the correct location

## Missing Domain Handler

If a domain is not mapped:

1. **Default to general-agent** for unknown domains
2. **Log unmapped domain** in tasks/verification-report.md
3. **Update mapping** after investigation

---

# Engineering Standards

* Every task must include happy path, edge case, and failure tests
* Large changes increase risk — prefer small, focused changes
* When behaviour changes, update documentation
* When architecture changes, update architecture.md
* When decisions are made, update decisions.md

---

# Agent Interaction Rules

Agents must not perform responsibilities assigned to another agent.

Examples:

The Architect does not write code.

The Reviewer does not write production code.

The Reviewer detects constitution drift disguised as refactoring or optimization.

The Implementer does not change requirements.

The Planner does not design architecture.

The Acceptance Agent does not implement features.

Maintain strict separation of concerns.

---

## Constitution Change Proposal Workflow

Any proposed change MUST follow this sequence:

### Step 1 — Detection

Any agent (usually Reviewer or Architect) flags a potential constitutional issue.

| Field | Description |
|---|---|
| Output file | `constitution-change-proposal.md` |
| Must include | Current rule, Proposed rule, Reason, Evidence, Risk if not changed |

### Step 2 — Review Escalation Agent

ONLY the `constitution-governance-agent` may evaluate constitution changes.

This agent:
* Validates necessity
* Checks for scope creep
* Ensures no contradiction with system goals
* Evaluates backward compatibility

| Field | Description |
|---|---|
| Output file | `constitution-change-review.md` |
| Possible outcomes | APPROVE, REJECT, NEEDS REVISION |

### Step 3 — Human Approval Gate

No constitution change is valid without explicit human approval.

This is a mandatory blocking step. No agent override is permitted.

The agent proposing the change must:

1. Present the proposed change with full rationale
2. Explain why the current rule is insufficient
3. List all alternatives considered and why they were rejected
4. Describe the risk of not making the change
5. Ask the user for explicit confirmation using the question tool

The agent must wait for human response before proceeding. If the human says no, the change is rejected. If the human requests modifications, the agent revises and re-presents.

### Step 4 — Controlled Update

If approved:

* Only the Memory Update Agent may apply changes.
* It must only apply the approved diff.
* It may not reinterpret rules.

### Enforcement Rule

The Reviewer Agent must explicitly check:

> "Does this change require constitution modification?"

If YES: Stop execution, trigger escalation workflow.
If NO: Continue normal workflow.

---

## Audit Requirement

Every constitution change must include:

* Changelog entry in `memory/decisions.md`
* Reasoning log in `memory/lessons.md`
* Impact summary in `memory/constitution-log.md`

---

## Constitutional Stability Principle

The constitution should evolve slower than the system it governs.

* Rare — only when the system breaks structurally
* Never during feature work
* Never as part of normal iteration cycles

---

## Branch Strategy

The project uses a feature branch workflow:

* `main` is always deployable and contains only verified, reviewed code
* All work happens on short-lived feature branches
* Branch naming: `task/{task-id}-{short-description}` (e.g., `task/001-user-auth-api`)
* Feature branches merge into `main` only after passing all verification and review phases
* Branches are deleted after merge
* No force pushes to `main`
* Commit messages follow conventional format: `type: description` (e.g., `feat: add user auth endpoint`)

---

# Definition of Done

Work is complete only when:

1. Acceptance criteria pass
2. Tests pass
3. Verification passes
4. Review issues resolved
5. Memory updated
6. Documentation updated

If any condition fails, work is not complete.

---

# Execution Model

## Execution Flow

### Sequential Phases

The standard workflow runs in this order:

1. **Phase 0** (optional) — Initialization: Bootstrap empty memory files with user input
2. **Phase 1** (memory-agent) — Load project context from memory/*
3. **Phase 2** (product-manager) — Define vision.md
4. **Phase 3** (prd-agent) — Write prd.md
5. **Phase 4** (architect-agent) — Design architecture.md
6. **Phase 5** (acceptance-agent) — Define acceptance.md
7. **Phase 6** (planning-agent) — Create backlog.md
8. **Phase 7** (task-selector) — Select task → current-task.md

### Loop (One Task at a Time)

For each task in the backlog:

9. **Phase 8** (test-agent) — Write task-tests.md
10. **Phase 9** (implementation-agent) — Write code
11. **Phase 10** (reviewer-agent) — Produce review-report.md
12. **Phase 11** (verification-agent) — Produce verification-report.md
13. **Phase 12** (acceptance-validator) — Produce acceptance-result.md
14. **Phase 13** (memory-update-agent) — Update memory files

If acceptance-result is FAIL:

- Do NOT proceed to next task
- Fix the failure
- Restart from Phase 8 for the same task

If acceptance-result is PASS:

- Move to next task in backlog
- Loop back to Phase 8

### Special Interruption: Phase 14

**Phase 14** (constitution-governance-agent) can interrupt at any time when:

- A reviewer or architect detects a constitutional issue
- The detected issue follows the escalation protocol defined in AGENTS.md

---
