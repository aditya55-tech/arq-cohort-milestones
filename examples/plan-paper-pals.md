# Milestone Plan: Paper Pals

> **This is an example.** Paper Pals is a made-up team, so you can see what a finished plan looks like.
> Start your own plan from [`templates/milestone-plan.md`](../templates/milestone-plan.md), not from this file.

## Team

| | |
|---|---|
| **Team name** | Paper Pals |
| **Track** | Research & Code Assistants |
| **Team lead** | Member A (`@member-a`) |
| **Team repository** | https://github.com/example/paper-pals |
| **Ideathon presentation** | https://example.com/paper-pals-ideathon-slides |

| Member | GitHub handle |
|---|---|
| Member A (lead) | `@member-a` |
| Member B | `@member-b` |
| Member C | `@member-c` |

## Overview

**The problem:** Final-year students spend hours reading research papers for their literature review, often just to find out whether a paper is relevant at all.

**Who the users are:** Final-year engineering students at Terna doing a literature review for their project or report.

**Why it matters:** A quick, trustworthy summary that points to where each claim comes from lets students decide in minutes which papers to read properly, without trusting a summary they can't check.

## Project details

**Tech stack:** Python, the ArQ Builder Kit's MCP starter (LangGraph agent plus an MCP tool server), Ollama with `llama3.2:3b` for development, a NEAR AI TEE-hosted model for demos, and Streamlit for a simple web page.

**Architecture:**

```
Student ──► Streamlit page ──► Agent (LangGraph, max 12 steps) ──► LLM (Ollama locally / NEAR AI TEE for demos)
                                     │
                                     └──► MCP tools: fetch_paper, split_sections, search_arxiv
```

The agent never reads the web directly. It can only call our three MCP tools, and those only talk to arxiv.org.

**Data and tools:** Public papers from arXiv only. Tools are read-only: `fetch_paper` (downloads a paper from an arXiv link), `split_sections` (splits it into sections) and `search_arxiv` (finds papers by keyword). No personal data is involved until the month 4 pilot, where we only store anonymous feedback.

**Mockups (optional):** A single page: paste an arXiv link, get a summary where every claim links to its section.

## Out of scope

- Paywalled papers or PDFs that students upload themselves.
- Writing the literature review for the student. It summarises; it doesn't write their report.
- Plagiarism checking.
- Any paper source other than arXiv.

## Standard deliverables

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 0a | Licence | MIT, added in month 2 | `LICENSE` file present |
| 0b | Documentation | A README with setup and run steps for Windows and macOS, kept up to date as features are added | A mentor follows the README on a fresh laptop and the agent runs |
| 0c | Testing guide | `pytest` tests for every MCP tool and for the agent's step limit, plus a `TESTING.md` saying how to run them; new features get new tests | A mentor runs `pytest` and every test passes |
| 0d | Short write-up | A short post on LinkedIn or our blog each month: what we built and one thing we learned | Post linked in the delivery report |
| 0e | Decision notes | One note in `docs/decisions/` per significant choice: what we chose, what we rejected, why, and the trade-off | Notes present in the repository |

## Deliverables by month

### Month 2: Core agent

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Paper summary | Given an arXiv link, the agent returns a summary of the paper's key claims, each pointing to the section it came from | Run it on the 3 papers the mentor gives; every claim matches the section it cites |
| 2 | Simple web page | A Streamlit page where you paste a link and see the summary | Paste a link on a laptop; the summary appears in under a minute |

### Month 3: Safe and private

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Step limit | The agent stops after 12 steps and tells the user why, instead of looping | Give it a broken link; it stops within 12 steps with a clear message |
| 2 | arXiv-only tools | Tools refuse any URL that is not on arxiv.org | Paste a non-arXiv link; it is refused with a message |
| 3 | Private model for demos | Switch to a NEAR AI TEE-hosted model with one setting, no code changes | Run with `LLM_BACKEND=nearai`; the logs show the TEE model being used |

### Month 4: Real-world testing

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Student pilot | After the Gate 2 safety check, 10 final-year students use it on their own topics; we record anonymous feedback | Testing report with all 10 sessions: what worked, what failed, and cost per summary |
| 2 | Top 3 fixes | Fix the three biggest problems the pilot found | Each fix linked to the feedback that caused it; the original failing case now works |

### Month 5: Improve and deploy

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Compare papers | Summarise 2 or 3 papers side by side, showing where they agree and disagree | Run it on 3 related papers; every comparison point cites a section |
| 2 | Deployed | A public link, running on the NEAR AI TEE model | The mentor opens the link and summarises a paper |

### Month 6: Final package and pitch (Gate 3)

No new features. We keep the standard deliverables up to date and complete the final evaluation package below.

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
- **Gate 2:** a flexible safety check with your mentor before real people use your agent, at any Build Day or office hours. It covers loop limits, secret handling, human approval for risky actions, a way to switch the agent off, and sandboxing where the tools need it. It is guidance, not pass or fail; only real personal data and exposed keys must be fixed before a pilot.
- **Gate 3:** final evaluation in month 6 by the mentor panel. ISTE publishes the results.

## Changes to this plan

<!-- Leave empty. Any later change is a new pull request that the mentor approves. -->
