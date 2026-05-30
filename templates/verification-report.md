# Verification Report

## Task ID

`{TASK-ID}`

## Verifier

{Agent name}

## Date

{YYYY-MM-DD}

## Overall Verdict

{PASS | FAIL}

---

## Build

| Check | Status | Output |
|-------|--------|--------|
| `{build command}` (e.g., `npm run build`) | {PASS / FAIL} | {error summary if failed} |

## Typecheck

| Check | Status | Output |
|-------|--------|--------|
| `{typecheck command}` (e.g., `npm run typecheck`) | {PASS / FAIL} | {error summary if failed} |

## Lint

| Check | Status | Output |
|-------|--------|--------|
| `{lint command}` (e.g., `npm run lint`) | {PASS / FAIL} | {error summary if failed} |

## Unit Tests

| Check | Status | Details |
|-------|--------|---------|
| `{test command}` (e.g., `npm run test`) | {PASS / FAIL} | {tests passed / total} |

## Integration Tests

| Check | Status | Details |
|-------|--------|---------|
| Integration test suite | {PASS / FAIL} | {tests passed / total} |

## Security Checks

| Check | Status | Details |
|-------|--------|---------|
| No hardcoded secrets | {PASS / FAIL} | {scan result} |
| Dependencies audited | {PASS / FAIL} | {vulnerability count} |
| Input validation present | {PASS / FAIL} | {verification method} |

## Coverage

| Metric | Result | Threshold | Status |
|--------|--------|-----------|--------|
| Statements | {%} | 80% | {PASS / FAIL} |
| Branches | {%} | 80% | {PASS / FAIL} |
| Functions | {%} | 80% | {PASS / FAIL} |
| Lines | {%} | 80% | {PASS / FAIL} |

## Evidence

{Paste relevant command outputs here — NOT summarized. Evidence is mandatory.}

```
# Build output
{paste output}

# Typecheck output
{paste output}

# Lint output
{paste output}

# Test output
{paste output}
```

## Conclusion

{Summary of verification findings}
