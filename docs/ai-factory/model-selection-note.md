# Model Selection Note

**Date:** 2026-07-02
**Author:** [YOUR NAME — YOUR ROLE]
**Project:** AI Run 2026 Self-Study (internal learning — no client data)
**Task:** Generate a first-draft list of test cases from a user story with acceptance criteria.
**Committed location:** docs/ai-factory/model-selection-note.md

---

## Evaluation Criteria

| # | Criterion | Why it matters for this task |
|---|-----------|------------------------------|
| 1 | Output accuracy | Test cases must map to the acceptance criteria, not generic placeholders. |
| 2 | Format compliance | Output must be a numbered list with test name, steps, and expected result — ready to paste into a test tool. |
| 3 | Edge case coverage | This task repeats every sprint; missing security and validation cases creates QA rework. |
| 4 | Cost per run | The task runs 5–10 times per sprint; marginal cost matters at volume. |

---

## Prompt Used

You are a QA assistant for a web application team.

User story:
"As an employee, I want to reset my password via email so that I can regain access if I forget it."

Acceptance criteria:
1. User enters a registered email on /forgot-password and receives a reset link by email.
2. Reset link expires after 24 hours.
3. New password must meet policy: minimum 8 characters, at least 1 uppercase letter, and 1 digit.
4. After a successful reset, the old password no longer works.
5. Invalid or expired token shows a clear error message without revealing whether the email exists.

Generate a numbered list of test cases.
For each test case include: Test name, Preconditions, Steps, Expected result.
Cover happy path and edge cases (invalid email, expired token, weak password, enumeration safety).
Maximum 10 test cases. No preamble — start with test case 1.

---

## Output Comparison

### Model A: Claude Sonnet 4 (via EPAM DIAL)

> 1. **Valid email sends reset link** — Preconditions: active user exists. Steps: submit registered email on /forgot-password. Expected: HTTP 200, reset email queued, generic success message shown.
> 2. **Unknown email shows generic response** — Preconditions: email not in database. Steps: submit unregistered email. Expected: same success message as valid email (no user enumeration).
> 3. **Expired token rejected** — Preconditions: reset token older than 24 hours. Steps: open link and submit new password. Expected: clear error that token is expired; no password change.
> 4. **Weak password rejected** — Preconditions: valid token. Steps: submit "abc123". Expected: validation error listing password policy rules.
> 5. **Old password invalid after reset** — Preconditions: password successfully changed. Steps: login with previous password. Expected: authentication failure.
> 6. **Invalid token format rejected** — Preconditions: malformed token in URL. Expected: error page without stack trace or internal details.

### Model B: GPT-4o (via EPAM DIAL)

> 1. Test password reset with valid email
> 2. Test password reset with invalid email format
> 3. Test password too short
> 4. Test successful login after reset
> 5. Test expired reset link
> 6. Test password without uppercase letter
>
> (Each item is a one-line title only. No preconditions, no steps, no expected results. Email enumeration case and old-password invalidation are not covered.)

---

## Scorecard

| Criterion | Model A score (1–3) | Model A evidence | Model B score (1–3) | Model B evidence |
|-----------|---------------------|------------------|---------------------|------------------|
| Output accuracy | 3 | All 5 acceptance criteria are covered, including enumeration safety and post-reset login. | 2 | Main flows are named but AC #4 and #5 are incomplete or missing detail. |
| Format compliance | 3 | Each case includes name, preconditions, steps, and expected result as requested. | 1 | Output is a title list only; required structure is missing. |
| Edge case coverage | 3 | Includes unknown email, expired token, weak password, invalid token, and old password check. | 2 | Basic validation cases only; security-oriented cases are thin. |
| Cost per run | 2 | Sonnet is mid-tier cost; acceptable for recurring sprint use. | 3 | GPT-4o response is shorter and cheaper for this prompt size. |
| **Total** | **11** | | **8** | |

---

## Decision

**Selected model:** Claude Sonnet 4 (via EPAM DIAL)

**Rationale:** Sonnet wins on the highest-priority criteria for this task — accuracy, format compliance, and edge case coverage. GPT-4o is cheaper, but its output would require significant manual editing before QA can use it, which offsets the cost advantage.

---

## Active Constraint

**What could change this decision within 30 days:**
If project policy limits DIAL model access or mandates a single client-approved model only, I will re-run this comparison with the approved toolchain and update this note.

---

## Revision history

| Version | Date | Change |
|---------|------|--------|
| 1.0 | 2026-07-02 | Initial commit |
