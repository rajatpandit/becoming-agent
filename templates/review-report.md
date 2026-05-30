# Review Report

## Task ID

`{TASK-ID}`

## Reviewer

{Agent name}

## Date

{YYYY-MM-DD}

## Overall Verdict

{PASS | FAIL}

---

## Requirement Adherence

| Requirement | Status | Notes |
|-------------|--------|-------|
| {requirement 1} | {MET / NOT MET} | {details} |

## Architecture Compliance

| Rule | Status | Notes |
|------|--------|-------|
| {architecture rule} | {COMPLIANT / DEVIATION} | {details} |

## Security Review

| Check | Status | Notes |
|-------|--------|-------|
| No hardcoded secrets | {PASS / FAIL} | |
| Input validation | {PASS / FAIL} | |
| Least privilege | {PASS / FAIL} | |

## Simplicity Review

- [ ] No premature optimization
- [ ] No unnecessary abstractions
- [ ] Code is clear and explicit

## Performance Review

- [ ] No unnecessary API calls
- [ ] No over-fetching
- [ ] Appropriate caching where needed

## Issues Found

| Issue | Severity | Description | Recommendation |
|-------|----------|-------------|----------------|
| {issue-1} | {critical / major / minor} | {description} | {recommendation} |

## Recommendations

{List of actionable recommendations — not blocking but valuable}

## Constitution Change Required

- [ ] {YES / NO} — Does this change require constitution modification?
- If YES: Stop execution, trigger escalation workflow via `templates/constitution-change-proposal.md`

---

## Conclusion

{Summary of review findings and overall assessment}
