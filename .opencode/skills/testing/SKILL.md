---
description: Testing patterns, conventions, and coverage standards.
---

# Testing Skill

## Purpose

Define testing standards and patterns for the project.

## Test Structure

```
tests/
├── unit/           # Unit tests (fast, isolated)
│   └── {module}/
│       └── {module}.test.ts
├── integration/    # Integration tests (cross-component)
│   └── {workflow}.test.ts
└── e2e/            # End-to-end tests (full system)
    └── {scenario}.test.ts
```

## Testing Conventions

- Use Arrange-Act-Assert (AAA) structure
- Mock external services at integration boundaries
- Test happy path, edge cases, and failure modes
- Name tests with descriptive prefixes: `describe()` and `it()` clauses
- Keep unit tests focused on single functions/modules

## Coverage Expectations

| Test Type | Coverage Target |
|-----------|----------------|
| Unit | 80%+ |
| Integration | Critical paths |
| E2E | Happy path + key failures |

## Rules

- Tests must be deterministic (no random values)
- Tests must be isolated (no shared state)
- Tests must not depend on network or filesystem
- Tests should run in under 10 minutes total