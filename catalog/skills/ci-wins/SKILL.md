---
name: ci-wins
description: Make a CI pipeline 2x to 4x faster by measuring the critical path, then parallelizing, caching and right-sizing runners in ranked PRs. Use for "CI wins", slow GitHub Actions, or PRs stuck waiting on checks.
trigger: '"CI wins", slow GitHub Actions, or PRs stuck waiting on checks.'
---

# CI wins

Cut CI wall time by at least 2x, aiming for 4x, without checking less.

Adapted from a prompt by Theo Browne, collected at https://flaviocopes.com/coding-agent-prompts/

## 1. Baseline

Pull the last 30 days of runs with `gh run list` and `gh run view --json jobs`. Report:

- median and p95 wall time per workflow, separating queue time from run time
- the critical path: the chain of jobs that decides when a PR goes green
- the slowest steps, and setup time repeated across jobs
- failure and rerun rate, with flaky jobs named
- billed minutes

Only work on the critical path changes wall time. Everything else is a cost win, so label it as one.

## 2. Look for wins

In rough order of value for risk:

1. Cancel superseded runs on the same PR
2. Skip jobs whose inputs did not change, keeping required checks reporting a status
3. Fix caching: dependencies, build output, browsers, Docker layers
4. Remove `needs` edges that are not real dependencies
5. Shard slow test suites by timing data
6. Fix or quarantine flaky tests, with an owner and an issue
7. Move to larger or third-party runners such as Blacksmith or Depot

For item 7, check current pricing and compare the 30-day cost. New vendors, spending, secrets access and repo settings are the owner's decision: write up the option, do not sign up or switch.

## 3. Open PRs

- One win per PR, on its own branch. Never push to the default branch.
- The first line of the description is `CI WINS`.
- Then: time before and after from real runs, estimated 30-day time and cost change, risk of merging (high, medium or low), how to roll back.
- Never drop a required check, widen token permissions, or expose secrets to fork PRs to save time.
- Treat release, signing and deploy workflows as high risk and open them as drafts.
- With more than 5 candidates, show the ranked list and get approval first.
- Ask before merging anything, including low-risk changes.

## 4. Report

One table, largest win first: PR, before, after, 30-day saving, risk. State the combined wall time, and say plainly if 2x was not reached and what is in the way.
