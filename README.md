# Multi-Agent Development Framework (Starter Pack)

A structured multi-agent development workflow for AI-powered development tools like opencode. This framework enforces requirement adherence, architectural consistency, code quality, and long-term maintainability through a structured 14-phase workflow.

---

## What Is This?

This is a **governance + workflow layer** that sits on top of your project. It defines:

- **What must always be true** (constitution.md)
- **How work is executed** (AGENTS.md — phases, agents, reviews)
- **Who does what** (agent definitions in `.opencode/agent/`)
- **What success looks like** (templates for tasks, tests, reviews)

---

## Quick Start

```bash
# Copy this starter pack to your new project root
cp -r sandbox/* /path/to/your/project/

# Customize the constitution with your product and tech stack
# Customize the agent definitions as needed
# Start the workflow from Phase 1
```

---

## Directory Structure

```
project/
├── constitution.md              # Permanent governing rules (edit first)
├── AGENTS.md                    # Workflow rules and agent definitions
├── .opencode/agent/
│   ├── memory-agent.md          # Phase 1: Load project context
│   ├── product-manager.md       # Phase 2: Define product vision
│   ├── prd.md                   # Phase 3: Write requirements
│   ├── architect.md             # Phase 4: Design architecture
│   ├── acceptance.md            # Phase 5: Define acceptance criteria
│   ├── planning.md              # Phase 6: Break work into tasks
│   ├── task-selector.md         # Phase 7: Pick the next task
│   ├── test.md                  # Phase 8: Write tests
│   ├── implementation.md        # Phase 9: Implement code
│   ├── reviewer.md              # Phase 10: Review implementation
│   ├── verification.md          # Phase 11: Verify quality signals
│   ├── acceptance-validator.md  # Phase 12: Validate completion
│   ├── memory-update.md         # Phase 13: Preserve learning
│   ├── frontend-dev.md          # Staff-level frontend specialist
│   ├── backend-dev.md           # Staff-level backend specialist
│   └── constitution-governance-agent.md  # Phase 14: Constitution changes
├── .opencode/skills/            # Optional domain-specific skills
├── memory/
│   ├── vision.md                # Product vision
│   ├── prd.md                   # Product requirements
│   ├── architecture.md          # System design
│   ├── acceptance.md            # Acceptance criteria
│   ├── backlog.md               # Task backlog
│   ├── progress.md              # Progress tracking
│   ├── decisions.md             # Decision log
│   └── lessons.md               # Lessons learned
├── tasks/
│   ├── current-task.md          # Active task definition
│   ├── task-tests.md            # Tests for current task
│   ├── review-report.md         # Review findings
│   ├── verification-report.md   # Verification results
│   └── acceptance-result.md     # Completion decision
├── templates/                   # Output format templates (blueprints)
├── src/                         # Source code
├── tests/                       # Test files
├── docs/                        # Documentation
└── memory/constitution-log.md   # Constitution change log
```

---

## The 14 Workflow Phases

| Phase | Agent | Inputs | Output | Purpose |
|-------|-------|--------|--------|---------|
| 1 | memory-agent | memory/* | project-context.md | Load project state |
| 2 | product-manager | User request, project-context | vision.md | Define product goals |
| 3 | prd-agent | vision.md | prd.md | Write testable requirements |
| 4 | architect | vision.md, prd.md | architecture.md | Design system |
| 5 | acceptance-agent | prd.md, architecture.md | acceptance.md | Define pass/fail criteria |
| 6 | planning-agent | prd.md, architecture.md, acceptance.md | backlog.md | Create executable tasks |
| 7 | task-selector | backlog.md, progress.md | current-task.md | Select next task |
| 8 | test-agent | current-task.md, acceptance.md, architecture.md | task-tests.md | Write tests first |
| 9 | implementation-agent | current-task.md, task-tests.md, architecture.md, acceptance.md | Code changes | Implement |
| 10 | reviewer-agent | Code + task + tests + architecture + acceptance | review-report.md | Review quality |
| 11 | verification-agent | Code changes | verification-report.md | Verify build, test, lint, typecheck |
| 12 | acceptance-validator | acceptance.md, verification-report.md, review-report.md | acceptance-result.md | PASS / FAIL decision |
| 13 | memory-update-agent | acceptance-result.md, review-report.md, verification-report.md | Updated memory/* | Preserve learning |
| 14 | constitution-governance | constitution-change-proposal.md | constitution-change-review.md | Evaluate constitution changes |

---

## Customization Guide

### 1. `constitution.md` (Required)

Edit sections 1-2 to match your project:

- **Section 1 (Product Philosophy):** Define your product's core purpose and 3-5 guiding principles.
- **Section 2 (Technical Stack):** List approved frameworks, languages, and hosted infrastructure. Add forbidden technologies.
- **Sections 3-12:** These are generic and should work for most projects. Adjust as needed.

### 2. `AGENTS.md` (Optional)

- **Repository Structure:** Adjust if you add/remove directories.
- **Branch Strategy:** Change naming conventions or commit formats.
- **Phase Descriptions:** Tailor input/output file paths to your project structure.

### 3. Agent Files (Optional)

Each `.opencode/agent/*.md` file defines an agent's responsibilities, inputs, outputs, and constraints. To customize:

- Adjust `INPUTS` and `OUTPUTS` to match your project's file structure
- Modify `RULES` to add project-specific constraints
- Add new agent files following the existing format

#### Specialized Implementation Agents

Two domain-specific implementation agents are included:

- **`frontend-dev.md`** — Staff-level frontend engineer. Handles UI components, pages, state management, accessibility, and UX flows. Use when the task-selector assigns domain `frontend` or tasks require component design, layout, or client-side logic.
- **`backend-dev.md`** — Staff-level backend engineer. Handles APIs, business logic, database operations, authentication, and background jobs. Use when the task-selector assigns domain `backend` or tasks require service-layer implementation.

These are domain specialists that the task-selector may invoke instead of the generic `implementation.md` agent. They share the same inputs/outputs but add domain-specific expertise.

#### Constitution Governance Agent

- **`constitution-governance-agent.md`** — Evaluates constitution change proposals. Triggered whenever the reviewer flags a "constitution drift" issue during Phase 10 review. This agent must never self-approve; it always presents the proposal to a human for explicit confirmation before any rule change goes through.

### 4. Skills (Optional)

Skills are domain-specific instruction sets that agents can load when a task matches their description. Create them in `.opencode/skills/{skill-name}/SKILL.md`.

To add a skill to an agent, add a `## Skills` section to the agent file:

```markdown
---

# Skills

Load the `{skill-name}` skill when implementing {description of matching tasks}.
```

### 5. Templates (Optional)

The `templates/` directory contains output format templates for all workflow artifacts. Modify these to match your project's conventions.

### 6. Memory Files

Populate `memory/` with files for phases 1-5. Start with:

- `memory/vision.md` — product vision (Phase 2 output)
- `memory/prd.md` — product requirements (Phase 3 output)
- `memory/architecture.md` — system design (Phase 4 output)
- `memory/acceptance.md` — acceptance criteria (Phase 5 output)

---

## Key Rules

1. **Requirements before code** — never write production code without a defined task
2. **Tests before implementation** — tests define expected behaviour
3. **Independent review** — implementation agents cannot review their own work
4. **Memory preservation** — update progress.md, decisions.md, lessons.md after every task
5. **Constitution changes require human approval** — no agent can modify the constitution without explicit consent

---

## Hierarchy of Authority

```
constitution.md  ← system invariants (immutable by default)
AGENTS.md        ← execution rules
architecture.md  ← system design
prd.md           ← requirements
vision.md        ← product definition
current-task.md  ← active execution context
```

Higher-priority documents override lower-priority documents. If conflicts occur, stop work, document the conflict, and request clarification.

---

## Related

- [opencode](https://opencode.ai) — The AI-powered development tool this framework is designed for

---

## Interview Prompts

Use these prompts to interview yourself (or ask an AI agent) and auto-generate the content for each document. Copy-paste a prompt into any AI chat to fill out the corresponding section for your project.

### Product Philosophy (`constitution.md` §1)

```
I'm starting a new project called {project name}. I need to fill out section 1
of my project's constitution.md file. Ask me questions one at a time to help me
articulate:

1. What problem does this product solve? Who is it for?
2. What are 3-5 principles that should guide every product decision?
3. What kind of product experience do I want to create?

After my answers, write the content for `constitution.md` section 1 (Product
Philosophy) — a Core Goal paragraph and a numbered list of Success Principles.
Output it wrapped in an edit command I can apply:
```
edit constitution.md
oldString: "{...}"
newString: "{...}"
```
```

### Technical Stack (`constitution.md` §2)

```
I need to fill out section 2 of my project's constitution.md. Ask me these
questions one at a time:

1. What frontend framework and language will I use?
2. Are there any frameworks I explicitly want to forbid?
3. What backend / database technology will I use?
4. Where will I host the project?

After my answers, write the content for `constitution.md` section 2 (Technical
Stack) with approved and forbidden technologies organized by Frontend, Backend,
and Hosting. Output it as an edit command targeting `constitution.md`.
```

### Architectural Domains (`constitution.md` §4)

```
Help me define section 4 of my project's constitution.md. Ask me:

1. What are the main engineering domains in this project?
   (e.g., Frontend, Backend, AI Agents, Data, etc.)
2. What are the rules for communication between domains?
3. Are there any APIs or contracts I need to keep stable?

Then write the "Domain Separation" section for `constitution.md` listing my
domains and the core rules governing cross-domain work. Output it as an edit
command targeting `constitution.md`.
```

### Memory Files (`memory/vision.md`, `memory/prd.md`)

```
I need to initialize my project's memory files. Let's start with vision.md
at `memory/vision.md`.

Ask me these questions one at a time:

1. In one sentence, what is the product goal?
2. Who are the primary users?
3. What is the core user journey? Walk me through how they discover,
   start using, and get value from the product.
4. What are the key features in v1?
5. What are the technical or business constraints?
6. What does success look like? (metrics)

After my answers, write a complete `memory/vision.md` file. Then move on to
`memory/prd.md`: ask me about the detailed functional requirements, edge cases,
and non-functional requirements. Output each as an edit command targeting the
correct file path.
```

### Architecture (`memory/architecture.md`)

```
I need to design my project's architecture. The output goes to
`memory/architecture.md`. Ask me these questions one at a time:

1. What is the overall system structure? (monolith, microservices, etc.)
2. What are the main services or modules and their responsibilities?
3. What APIs or communication protocols exist between services?
4. What is the database structure? (key tables / collections)
5. What external services will I integrate with?
6. What is the folder/file structure for the codebase?

After my answers, write a complete `memory/architecture.md` with services,
data model, API contracts, and folder structure. Output as an edit command.
```

### Agent Customization (`.opencode/agent/*.md`)

```
I need to customize my workflow agents. The agent files are in
`.opencode/agent/`. Ask me:

1. Are there any additional input files each agent should read?
2. Are there project-specific rules I should add to each agent?
3. Should any agent have additional responsibilities beyond the defaults?
4. Do I need any new agents beyond the default set?

Then update each agent file with my project's specific inputs, rules, and
responsibilities. Output each change as an edit command targeting the correct
`.opencode/agent/{agent-name}.md` file.
```

### Skills Creation (`.opencode/skills/*/SKILL.md`)

```
I want to create domain-specific skills for my project. Skills go in
`.opencode/skills/{name}/SKILL.md`. Ask me:

1. What domain-specific knowledge does my frontend agent need?
   (framework patterns, component conventions, state management)
2. What domain-specific knowledge does my backend agent need?
   (database patterns, API design rules, auth patterns)
3. What testing patterns should my test agent follow?
4. Are there any special UX or design patterns I should codify?

Then create a SKILL.md file for each domain using the patterns and conventions
I described. Output each as a write command: `write .opencode/skills/{name}/SKILL.md`.
```

### Branch & Commit Conventions (`AGENTS.md`)

```
Help me define my project's branch strategy and commit conventions for the
Branch Strategy section in `AGENTS.md`. Ask me:

1. Branch naming convention (e.g., task/{id}-{description}, feature/{name})
2. Commit message format (e.g., conventional commits, semantic commits)
3. Merge strategy (squash, rebase, merge commit)
4. Any branch protection rules?

Then write the Branch Strategy section content for `AGENTS.md`. Output it as
an edit command targeting `AGENTS.md`.
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `memory-agent` says "first-run scenario" or memory is empty | Run Phase 0 bootstrap: customize constitution.md, then fill memory/vision.md, memory/prd.md, memory/architecture.md, memory/acceptance.md before proceeding |
| Build fails after implementation | Check implementation.md quality checklist; verify tests pass; revert recent changes if build was previously green |
| Reviewer flags "constitution drift" | Stop immediately; review reviewer.md review areas; if constitutional issue, trigger Phase 14 (constitution-governance-agent) |
| `tasks/` directory missing placeholder files | Create the missing file under tasks/ with a one-line placeholder header |
| Multiple tasks running simultaneously | Cancel all non-active tasks; verify progress.md shows only one "in_progress" task |
| Acceptance validator returns "FAIL" | Read the FAIL criterion in acceptance-result.md; fix; restart from Phase 8 (test creation) |
| `constitution-governance-agent` rejects proposal | Review rejection rationale; gather stronger evidence; revise proposal; re-submit |

---

## What Happens in Each Phase

```
                    ┌─────────────┐
                    │   PHASE 0   │ ← First-time bootstrap
                    └──────┬──────┘
                           │ (optional)
                    ┌──────▼──────┐
                    │   PHASE 1   │ ← memory-agent / project-context.md
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   PHASE 2   │ ← product-manager / vision.md
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   PHASE 3   │ ← prd-agent / prd.md
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   PHASE 4   │ ← architect / architecture.md
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   PHASE 5   │ ← acceptance / acceptance.md
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   PHASE 6   │ ← planning / backlog.md
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │   PHASE 7   │ ← task-selector / current-task.md
                    └──────┬──────┘
                           │
                           ▼
                    ┌─────────────────┐
               ┌────│  LOOP: ONE TASK │
               │    │   AT A TIME     │
               │    └─────────────────┘
               │           │
               │    ┌──────▼──────┐
               │    │   PHASE 8   │ ← test / task-tests.md
               │    └──────┬──────┘
               │    ┌──────▼──────┐
               │    │   PHASE 9   │ ← implementation / code
               │    └──────┬──────┘
               │    ┌──────▼──────┐
               │    │   PHASE 10  │ ← reviewer / review-report.md
               │    └──────┬──────┘
               │    ┌──────▼──────┐
               │    │   PHASE 11  │ ← verification / verification-report.md
               │    └──────┬──────┘
               │    ┌──────▼──────┐
               │    │   PHASE 12  │ ← acceptance-validator / acceptance-result.md
               │    └──────┬──────┘
               │     PASS──────▶┼────── FAIL
               │     │          │ (retry Phase 8)
               │     │          │
               │     ▼          │
               │ ┌──────────┐   │
               │ │ PHASE 13 │   │
               │ │memory-update│ │
               │ └────┬─────┘   │
               │      │         │
               │      ▼         │
               │ ┌──────────┐   │
               │ │next task?│   │
               │ └────┬─────┘   │
               │      │ yes      │
               │      └──────────┘
               │
               ▼
        ┌─────────────────────┐
        │   PHASE 14          │
        │ constitution-gov.   │ ← Anytime interrupt
         └─────────────────────┘
```

Phase 0 flows into Phase 1, which feeds Phases 2-7 sequentially.
```
