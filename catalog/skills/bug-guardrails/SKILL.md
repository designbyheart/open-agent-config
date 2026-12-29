---
name: bug-guardrails
description: Review past bugs and regressions, then add types, lint rules and CI checks that would have caught them. Use for "bug guardrails", recurring regressions, or the same mistake appearing in several fixes.
trigger: '"bug guardrails", recurring regressions, or the same mistake appearing in several fixes.'
---

# Bug guardrails

Turn bugs this codebase already paid for into checks that stop them coming back.

Adapted from a prompt by Boris Cherny, collected at https://flaviocopes.com/coding-agent-prompts/

## 1. Collect the bugs

Default to the last 6 months. Use merged fix PRs, reverts, hotfixes, linked tickets and review comments that caught a real defect. If an issue tracker or error monitor is connected, use it too.

For each bug record: the fix, the commit that introduced it if known, the root cause in one line, and whether a static check could have seen it. Skip bugs you cannot explain.

## 2. Group by cause

Group by the mistake, not by the feature. Count each group. Work on groups with 2 or more bugs first, or a single bug with serious impact.

## 3. Pick the cheapest check that works

1. Make the bad state impossible in the type system
2. Turn on an existing compiler flag or lint rule
3. Write a small custom lint rule
4. Add a CI check
5. Add a test, only when nothing static can catch it

Avoid rules that need regular suppressions. A noisy rule gets disabled, and then it catches nothing.

## 4. Prove it

For every check:

- Run it against the code from before the fix. It must fail there.
- Run it against the current code. Fix real hits, and count false positives.
- Measure the time it adds to lint, type check or CI.

A check that does not fail on the old code does not count toward coverage.

## 5. Open PRs

- One check per PR, with the fixes it requires. Never push to the default branch and never merge.
- The first line of the description is `BUG GUARDRAILS`.
- Then: the past bugs it would have caught, with links, false positives found, time added, and risk (high, medium or low).
- If the existing violations are too many for one PR, enforce on changed files first and say so.
- With more than 5 candidates, show the ranked list and get approval first.

## 6. Report

State coverage as caught bugs over all bugs reviewed. Aim for 90%, but expect less: many bugs are logic errors no static check can see. Never inflate the number. List the uncaught groups and why.
