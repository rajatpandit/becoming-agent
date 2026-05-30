# constitution.md

## Purpose

This document defines the permanent governing rules of the project.

The contents of this file have higher authority than:

* vision.md
* prd.md
* backlog.md
* current-task.md

Changes require explicit approval.

---

# 1. Product Philosophy

## Core Goal

{Define your product's core purpose and the problem it solves.}

## Success Principles

{List 3-5 principles that guide product decisions. Examples:
1. User value over feature count
2. Reliability over speed of delivery
3. Simplicity over complexity
4. Data-driven decisions over assumptions
5. Security by default}

---

# 2. Technical Stack

## Frontend

Approved technologies:

* {Your frontend framework}
* {Your language}

Forbidden technologies:

* {List technologies you want to avoid}

## Backend

Approved technologies:

* {Your backend/database}

## Hosting

Approved infrastructure:

* {Your hosting providers}

---

# 3. Architectural Principles

## Principle 1

Business logic must not live in UI components.

## Principle 2

Agent logic must be isolated behind adapters. AI behaviour is testable independently.

## Principle 3

Database access must be abstracted through services.

## Principle 4

Prefer composition over inheritance.

## Principle 5

Prefer explicit code over magic abstractions.

## Principle 6

AI interactions must be observable, deterministic where possible, and reversible.

---

# 4. Architectural Domain Principles

## System Domain Separation Principle

The system is composed of strictly separated engineering domains:

* Frontend Domain (UI/UX)
* Backend Domain (Services/Data/Logic)
* Architecture Domain (System Design)
* Requirements Domain (Product Definition)
* Testing Domain (Verification)

---

### Core Rule

Each domain must remain internally consistent and externally isolated.

Cross-domain implementation is prohibited unless explicitly mediated by architecture definition.

---

### Interpretation Rule

Constitution defines **what must be true**.

AGENTS.md defines **how it is enforced operationally**.

If conflict exists:

* constitution.md defines intent
* AGENTS.md defines execution mechanism

---

## API Contract Immutability Principle

Once an API contract is defined in architecture.md:

* It must remain stable for the duration of an implementation cycle
* Frontend and backend agents must treat it as authoritative
* Changes require explicit architectural revision before implementation resumes

### What This Ensures

* frontend/backend decoupling integrity
* prevention of silent contract drift
* predictable system integration behavior

# 5. Authority Hierarchy

The system follows a strict precedence model:

1. constitution.md (system invariants)
2. AGENTS.md (execution rules)
3. architecture.md (system design)
4. prd.md (requirements)
5. vision.md (product definition)
6. current-task.md (active execution context)

Lower levels MUST NOT contradict higher levels.

If contradiction occurs:

* halt execution
* escalate for resolution

---

# 6. Development Workflow

The system enforces a structured multi-agent development workflow defined in AGENTS.md.

Core workflow constraints:

* Requirements must exist before any implementation begins
* Tests must be defined before production code is written
* All implementation must pass independent review by a separate agent
* Verification of build, test, lint, and typecheck is mandatory before acceptance
* Memory files must be updated after each completed task to preserve continuity
* Agent roles must not be mixed — each agent operates within its defined scope

---

# 7. Testing Standards

Every feature requires:

* Unit tests
* Integration tests where appropriate

Minimum Coverage Target:

80%

---

# 8. Security Requirements

Never:

* Hardcode secrets
* Log credentials
* Expose internal APIs

Always:

* Validate inputs
* Sanitize outputs
* Apply least privilege
* Protect sensitive user data

---

## Data Retention Principles

User data and user-generated content are owned by the user.

* User data must never be used for model training or fine-tuning without explicit consent
* Data must be retained for the lifetime of the user's account
* Account deletion must remove all user data
* No third-party data sharing — processing occurs only through approved services with documented data handling
* Data must be encrypted at rest where feasible

---

# 9. Performance Standards

Avoid:

* Unnecessary network calls
* Premature optimization
* Over-fetching data

Measure before optimizing.

---

# 10. Documentation Standards

Architecture changes require:

* architecture.md update

Major decisions require:

* decisions.md update

Completed work requires:

* progress.md update

---

# 11. Decision-Making Rules

When multiple solutions exist:

Priority order:

1. Simplicity
2. Maintainability
3. Reliability
4. Performance
5. Development speed

---

# 12. Modification Rules

Constitution changes are rare.

A change must include:

* Reason
* Impact
* Alternatives considered
* Approval

No agent may modify this file without following the Constitution Change Process defined in `AGENTS.md` (§Constitution Change Proposal Workflow).
