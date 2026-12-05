# Milestone Plan: <Team name>

<!--
How to use this template
1. Copy this file to plans/<team-slug>.md
2. Fill in every section. Delete these comments and the example rows.
3. Open a pull request titled "Plan: <team name>" that adds only this file.
Write in your own words. Be specific: every deliverable needs a way to check it.
-->

## Team

| | |
|---|---|
| **Team name** | |
| **Track** | <!-- Safe & Controlled AI / Private & Verifiable AI / Research & Code Assistants / Campus & Industrial Operations / Open Innovation --> |
| **Team lead** | <!-- name and GitHub handle --> |
| **Team repository** | <!-- link --> |

| Member | GitHub handle |
|---|---|
| | |
| | |

## Overview

<!-- 3 short parts. -->

**The problem:**

**Who the users are:**

**Why it matters:**

## Project details

**Tech stack:**

**Architecture:** <!-- How the parts fit together. A diagram or sketch is welcome. -->

**Data and tools:** <!-- What data the agent uses, and what tools it can call. Say whether any personal data is involved. -->

**Mockups (optional):**

## Out of scope

<!-- What the project will NOT do. This keeps expectations realistic. -->

-
-

## Deliverables by month

<!--
One table per month. Rows 0a to 0e are standard and appear in EVERY month.
After them, add your own features, numbered 1, 2, 3...
"How to verify" must be something a mentor can actually do and see the result of.

The suggested stages below are a path, not a rule. You can reorder, merge or replace
them. Your mentor approves your choice when approving this plan (Gate 1).

Delete the two italic example rows once you have added your own.
-->

### Month 1: Design and setup

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 0a | Licence | A licence in the repository | Licence file present |
| 0b | Documentation | A README with setup steps and how to run the agent, plus comments in the code where needed | Mentor follows the README on a fresh machine and the agent runs |
| 0c | Testing guide | Tests for the core functions, and instructions for running them | Mentor runs the tests and they pass |
| 0d | Short write-up | A short post on what was built this month, usable for the ArQ and ISTE showcase | Post linked in the delivery report |
| 0e | Decision notes | A note for each significant design choice made this month: what was chosen, what was rejected, why, and the tradeoff | Notes present in the repository |
| 1 | *Example (research assistant): Paper summary* | *Given a link to a research paper, the agent returns a summary of its key claims, each pointing to the section it came from* | *Run it on 3 papers; every claim matches the section it cites* |
| 2 | *Example (code review assistant): Pull request review* | *The agent reviews a pull request and comments on bugs it finds, with a suggested fix for each* | *Run it on a pull request with 3 planted bugs; it flags at least 2 with a sensible fix* |

### Month 2: Core agent

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 0a | Licence | | |
| 0b | Documentation | | |
| 0c | Testing guide | | |
| 0d | Short write-up | | |
| 0e | Decision notes | | |
| 1 | | | |

### Month 3: Safe and private

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 0a | Licence | | |
| 0b | Documentation | | |
| 0c | Testing guide | | |
| 0d | Short write-up | | |
| 0e | Decision notes | | |
| 1 | | | |

### Month 4: Real-world testing

<!-- Real users or real data, as your project allows. Gate 2 (safety review) must be passed before any real-user pilot. -->

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 0a | Licence | | |
| 0b | Documentation | | |
| 0c | Testing guide | | |
| 0d | Short write-up | | |
| 0e | Decision notes | | |
| 1 | | | |

### Month 5: Improve and deploy

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 0a | Licence | | |
| 0b | Documentation | | |
| 0c | Testing guide | | |
| 0d | Short write-up | | |
| 0e | Decision notes | | |
| 1 | | | |

### Month 6: Final presentation

<!-- This month also includes the final evaluation package (see below). -->

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 0a | Licence | | |
| 0b | Documentation | | |
| 0c | Testing guide | | |
| 0d | Short write-up | | |
| 0e | Decision notes | | |
| 1 | | | |

### Final evaluation package (month 6)

| Deliverable | What it must show |
|---|---|
| Working agent | Solves the problem in this plan, end to end |
| Public GitHub repository | Clean code, a licence, setup instructions anyone can follow, no secrets, every change merged through a reviewed pull request |
| Decision notes | One short note per significant design choice, written by the team |
| Safety and privacy note | What the agent can and cannot do, loop limits, sandboxing, how personal data is handled, how a human stops it |
| Testing report | What it was tested with (real users or real data), what worked, what failed, cost per task |
| Technical report (4 to 6 pages) | Architecture, models and tools used, evaluation results, next steps |
| Demo video (3 minutes) | The agent solving a real task, start to finish |
| Final pitch | 5-minute live demo and pitch, plus Q&A |

## Gates

These apply to every team and are not up for change:

- **Gate 1:** this plan is approved by the mentor, at the end of month 1.
- **Gate 2:** safety review before any real-user pilot. It checks loop limits, secret handling, human approval for risky actions, a way to switch the agent off, and sandboxing where the tools need it.
- **Gate 3:** final evaluation in month 6 by the mentor panel. ISTE publishes the results.

## Changes to this plan

<!-- Leave empty. Any later change is a new pull request that the mentor approves. -->
