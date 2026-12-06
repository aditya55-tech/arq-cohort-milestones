# Delivery: Paper Pals, Month 6

> **This is an example.** Paper Pals is a made-up team, so you can see what a finished month 6 delivery looks like.
> Month 6 has no new features: it brings together the final evaluation package for Gate 3.
> Start your own from [`templates/delivery.md`](../templates/delivery.md), not from this file. The matching plan is [`plan-paper-pals.md`](plan-paper-pals.md), and the month 2 delivery is [`delivery-paper-pals-month-2.md`](delivery-paper-pals-month-2.md).

## Team and month

| | |
|---|---|
| **Team** | Paper Pals |
| **Month** | 6 |
| **Team repository at the delivered commit or tag** | https://github.com/example/paper-pals/tree/v1.0 |

## Deliverables

All file paths below are in our team repository at the tag above.

| # | Deliverable | Where (file or link) | How to test |
|---|---|---|---|
| 0b | Documentation | `README.md`: final setup steps, plus a new "Deploying" section | Follow the README on a fresh laptop; the agent runs locally and the deploy steps work |
| 0c | Testing guide | `tests/`, `TESTING.md`: 31 tests, including the step limit, arXiv-only tools and paper comparison | Run `pytest`: all 31 pass |
| 0d | Short write-up | https://example.com/paper-pals-final (your post's link goes here) | Read the post |
| 0e | Decision notes | `docs/decisions/009-keep-tee-model-for-demo.md` | Read the note |

No feature rows this month, and no licence row (that was checked in month 2).

## Changes from the plan

None.

## What's blocked

Nothing.

## AI use

- Claude helped us turn our pilot notes into the first draft of the testing report; we checked every number against our session logs.
- We wrote the technical report and recorded the demo video ourselves.

## Month 6 only: final evaluation package

| Item | Where (file or link) |
|---|---|
| Working agent | https://paper-pals.example.app (summarises one paper, or compares 2 or 3, on the NEAR AI TEE model) |
| Public GitHub repository (licence, setup instructions, no secrets) | https://github.com/example/paper-pals (public; MIT licence; history checked for secrets) |
| Decision notes | `docs/decisions/`: 9 notes, from 001 (MCP tools) to 009 |
| Safety and privacy note | `docs/SAFETY.md`: the 12-step limit, arXiv-only tools, no personal data stored, and how to switch the agent off |
| Testing report (what it was tested with, what worked, what failed, cost per task) | `docs/testing-report.md`: 10 pilot students, 41 papers; 34 good summaries, 7 with a wrong section citation (all two-column PDFs); about US $0.003 per summary on the NEAR AI model |
| Technical report (4 to 6 pages) | `docs/technical-report.pdf` (5 pages) |
| 3-minute demo video | https://example.com/paper-pals-demo (your video's link goes here) |
| Final pitch (5-minute live demo and pitch, plus Q&A) | Slides: `docs/final-pitch.pdf`. Ready for the final evaluation |
