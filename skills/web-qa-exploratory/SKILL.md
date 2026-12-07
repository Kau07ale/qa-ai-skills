---
name: "web-qa-exploratory"
description: "Exploratory QA of a web app or feature in the browser: finds, reproduces and documents bugs with evidence, a health score and a QA report."
---

Methodology adapted from garrytan/gstack (`qa`, `qa-only`), without gstack's installer, scripts, hooks or telemetry. Use whatever browser tools this session has (Chrome DevTools MCP, the Playwright plugin, the built-in browser or Claude in Chrome).

## Modes

- **Report-only (default)**: find and document. Never edit product code, tests, config or dependencies, and never commit.
- **Fix**: only when the user explicitly asks to fix. For each bug: reproduce → write a regression test that fails first → fix the root cause → re-test → record before/after evidence.

Depth:
- **Quick** (~3 min): home + top 5 navigation targets; loads, console errors, broken links.
- **Full** (default with a URL): every reachable page in scope; 5–10 evidenced issues, never invented.
- **Regression**: run Full against a previous report and list fixed vs new issues and the score delta.

## 1. Scope

- Target: URL, page or flow. If none is given and there's a repo on a feature branch, map the diff to pages (`git diff <base>...HEAD --name-only`, `git log <base>..HEAD --oneline`) and test changed and adjacent flows.
- If a test plan or BDD scenarios (CTxx) exist for the task, use them as the charter source.
- Never ask for credentials in chat. If the flow needs login, ask the user to sign in in the browser or provide a test account through the project's own config. Never sign the user out or switch accounts yourself.
- On non-local environments, list any data-changing actions (submit, delete, payment) and get one confirmation before doing them.

## 2. Charters (write before probing)

For each behavior under test, write: contract (expected result), risk, entry point, data/isolation, and exit condition. Don't invent the plan after the fact.

## 3. Probe loop

1. **Baseline first**: demonstrate the happy path works — observe the expected result and its durable effect (saved data, state after refresh), not just that the page loaded.
2. **Then challenge each rule**: for each documented input rule, one probe that breaks only that rule while satisfying the others (empty, invalid, boundary values, long text, special characters, double submit, back/refresh).
3. One interaction per probe; check the console and failed network requests after each.
4. **Confirm before reporting**: replay the exact failing steps from the same starting state. Then minimize to the shortest repro.
5. Stop when every scoped contract is tested or blocked; list what wasn't covered.

## 4. Per-page checklist

1. Visual: layout breaks, clipped text, broken images, alignment.
2. Every button, link and control does what it says.
3. Forms: empty submit, invalid data, edge cases.
4. Navigation: in/out paths, back button, deep links, mobile menu.
5. States: empty, loading, error, overflow.
6. Console and network: JS exceptions, 4xx/5xx, CORS, mixed content.
7. Responsive (mobile ~375px, tablet) when relevant.
8. Accessibility basics: labels, alt text, keyboard reach, focus traps, contrast (use the a11y-debugging skill for depth).

Framework hints: Next.js — hydration errors, `_next/data` 404s, test routing by clicking links; SPA — stale state on return, back/forward history.

## 5. Issue taxonomy

**Severity**
- critical: blocks a core workflow, data loss, security/privacy exposure, crash.
- high: major feature broken, no workaround.
- medium: works with noticeable problems; workaround exists.
- low: cosmetic, copy, minor friction.

**Categories** (one primary per root cause, deduplicated across pages): Functional, Visual/UI, UX, Content, Performance, Console/Errors, Links, Accessibility.

## 6. Health score

Per category start at 100 and deduct per issue: critical −25, high −15, medium −8, low −3 (floor 0).
Console: 0 errors 100; 1–3 → 70; 4–10 → 40; 11+ → 10.
Links: −15 per unique broken destination.

| Category | Weight |
|---|---|
| Functional | 20% |
| Console | 15% |
| UX | 15% |
| Accessibility | 15% |
| Links | 10% |
| Visual | 10% |
| Performance | 10% |
| Content | 5% |

Score = Σ(category score × weight) / Σ(weights of tested categories). Exclude untested categories and mark partial scores as provisional.

## 7. Report

Write in the user's language.

```
# QA Report: <app/feature>

Date | URL/Environment | Branch/Build | Mode | Scope | Pages visited

## Health Score: NN/100
<table per category>

## Top 3 to fix
1. ISSUE-001: <title> — <one line>

## Console health
| Error | Count | First seen |

## Summary by severity

## Issues
### ISSUE-001: <short title>
Severity | Category | URL
Description: expected vs actual
Repro steps:
1. ...
2. ...
3. Observe: ...
Evidence: screenshots, console, request/response

## Not covered / blocked

## Proposed regression tests (report-only) or Fixes applied (fix mode)
```

For each proposed regression test, state what it protects, what regression makes it fail and why existing coverage doesn't catch it. If the bugs are going to Azure DevOps, offer to format each issue in the team's bug template.

## Rules

- During discovery, test black-box like a user; read source only to map changes to pages.
- Never claim success without evidence; timeouts, refusals and missing prerequisites are not passes.
- Use `[REDACTED]` for any credential, token or cookie value in evidence.