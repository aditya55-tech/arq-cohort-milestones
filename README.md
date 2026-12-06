# ArQ Cohort Milestones

This repository is where teams in the **ArQ × NEAR AI Builder Cohort** submit their **milestone plan** and their **monthly milestone deliveries**.

Your code does **not** live here. Each team keeps its code in its own GitHub repository. This repository only holds two kinds of file:

- your **plan** (one file, written in month 1), and
- your **delivery reports** (one file per month).

Everything is submitted as a **pull request** (PR), so your mentor can review it, comment on it and approve it in one place.

> Dates in the cohort are tentative (about October 2026 to March 2027). They can shift for exams, college events or other reasons. ArQ and ISTE will announce each Build Day date.

> **This repository will keep improving as the cohort goes on.** When details are confirmed (dates, credits, Build Day schedule), or when we change something based on your feedback, we update the README, templates and examples here and announce each change in the cohort group. Always copy the latest template. Plans that are already approved stay valid; you don't need to redo them.

---

## How it works

```
Month 1            Months 2 to 5                       Month 6
────────           ───────────────────────────         ──────────────────────
Plan PR     ──►    Delivery PR  ──►  Build Day  ──►    Delivery PR + final package
(Gate 1)           (2 days before)   (review)          (Gate 3)
```

1. **Month 1: you write a milestone plan.** The mentor approves it. This is **Gate 1**.
2. **Months 2 to 5: you deliver that month's milestone. Month 6: you deliver the final package.** Each time, you open a delivery PR at least **2 days before** the Build Day. In month 1, your plan PR is what you hand in.
3. **On the Build Day** at the college, you demo, explain and change your project live.
4. **Result:** each milestone is **accepted** or **not accepted**.

---

## Step 1: Submit your milestone plan (month 1)

1. **Fork** this repository.
2. Copy [`templates/milestone-plan.md`](templates/milestone-plan.md) to `plans/<team-slug>.md`.
   The team slug is your team name in lowercase with hyphens, for example `paper-pals`.
3. Fill in every section. Delete the example rows and the instructions in `<!-- comments -->`.
   Not sure what a good plan looks like? See the [example plan](examples/plan-paper-pals.md) from a made-up team.
4. Open a pull request titled `Plan: <team name>`. Add **only** your plan file.
5. Your mentor reviews it and may ask for changes. When the mentor approves and merges it, you have passed **Gate 1**.

The plan is what every later milestone is checked against, so be specific about what you will build and how someone can check it.

**Changing the plan later.** Open a new PR that edits your plan file and explain why. The mentor must approve it before it counts.

---

## Step 2: Submit your monthly delivery

From month 2, at least **2 days before** each Build Day:

1. Copy [`templates/delivery.md`](templates/delivery.md) to `deliveries/<team-slug>/month-<n>.md`, for example `deliveries/paper-pals/month-2.md`.
2. Fill it in. Link to your team repository at a specific **commit or tag**, so we all look at the same code.
   See the example deliveries for [month 2](examples/delivery-paper-pals-month-2.md) and for [month 6](examples/delivery-paper-pals-month-6.md), the final package, to see what finished ones look like.
3. Open a pull request titled `Delivery: <team name>, Month <n>`. Add **only** that file.
4. The mentor reviews it before the Build Day and picks a file or pull request in your repository to ask about.

Use the [submission checklist](SUBMISSION_CHECKLIST.md) before you open any PR.

---

## The Build Day

Once a month, mentors and all teams meet at the college. Each team gets about 15 minutes:

| Part | What happens |
|---|---|
| **Demo** (5 min) | Show what the agent does, as a user would see it. |
| **Walkthrough** (5 min) | The mentor picks a member and a file or design choice on the spot. That member explains how it works and why it was built that way. |
| **Change it live** (5 min) | A member makes a small change to the code. |

The mentor's review of your PR plus the Build Day together decide whether the milestone is accepted.

**Month 1 Build Day** is about your plan: your plan PR (Gate 1) is what you hand in this month, instead of a milestone delivery. The Build Day is for reviewing plans and helping teams get their setup working (Python, Git, local models), so month 2 can go straight into building the core feature.

---

## Results and rules

- Each milestone is **accepted** or **not accepted**, judged against your approved plan.
- **Partial delivery is not accepted.** Every deliverable in that month's table must be there and must pass its "how to verify" check.
- If a milestone is not accepted, you can **resubmit once within 7 days**. If the resubmission is not accepted either, the milestone counts as **missed**.
- Missing **one** milestone: a written warning and a recovery plan agreed with your mentor.
- Missing **two milestones in a row**, or two Build Days without notice: removal from the cohort.
- You get written feedback and your result within a week of the Build Day.
- Mentor decisions are final. You can appeal once, in writing, to the ArQ program lead.

Milestones may be paused or rescheduled for exams or college events. ArQ and ISTE will publish new dates when that happens.

---

## Gates

| Gate | When | What |
|---|---|---|
| **Gate 1** | End of month 1 | Your plan is approved. |
| **Gate 2** | When you're ready for real users | A flexible safety check with your mentor (see below). |
| **Gate 3** | Month 6 | Final evaluation by the mentor panel. ISTE publishes the results. |

**Gate 2, the safety check.** When your team is ready to let real people use your agent, go through this checklist with your mentor, at any Build Day or in office hours. It is **guidance, not pass or fail**, and it does not affect whether a milestone is accepted. The mentor will point out anything to improve; the only things that must be fixed before a pilot are handling real personal data without permission and exposed API keys.

- **Loop limits:** a maximum number of steps or retries, and it stops and alerts a human after repeated failures.
- **Secrets:** API keys are in `.env` or a secrets manager, never in code, screenshots or chat.
- **Human approval:** risky or irreversible actions (sending messages, payments, deleting data) need a human to approve.
- **Off switch:** there is a way to switch the agent off.
- **Sandboxing:** where the agent's tools touch the network or file system, they run with limits.

**Gate 3, the final evaluation.** Monthly milestones are pass or fail. The final evaluation uses a rubric (working functionality, code quality, safety and privacy, user impact, documentation, teamwork), and the mentor panel uses it to pick the **top 3 teams**. ISTE publishes the results. Every member of a team that passes the final milestone gets a completion certificate from ArQ and ISTE TEC.

---

## Suggested monthly stages

You can reorder, merge or replace these in your plan. The mentor approves your choice at Gate 1.

| Month | Stage |
|---|---|
| 1 | Your plan, as a pull request (Gate 1) |
| 2 | Core agent: your main feature works end to end |
| 3 | Safe and private |
| 4 | Real-world testing (real users or real data, as your project allows) |
| 5 | Improve and deploy |
| 6 | Final package and pitch (Gate 3) |

What stays the same for every team: the plan in month 1 (Gate 1), one milestone a month from month 2 to month 5, a flexible safety check (Gate 2) before any real-user pilot, and the final package in month 6 (Gate 3).

---

## The month 6 final package

Your month 6 delivery brings together everything for Gate 3:

- Working agent
- Public GitHub repository (clean code, a licence, setup instructions, no secrets)
- Decision notes
- Safety and privacy note
- Testing report: what it was tested with, what worked, what failed, cost per task
- Technical report (4 to 6 pages)
- 3-minute demo video
- Final pitch (5-minute live demo and pitch, plus Q&A)

---

## Rules about AI and your own work

- You may use AI tools. But **every member must be able to explain and change any part of the project**, not only the parts they wrote.
- **PR descriptions:** AI can help you write them, but check they are accurate, and every member must be able to explain them.
- **Decision notes** explain *your* reasoning: what you chose, what you rejected, and why. AI can help with the wording, but the decisions and the reasons must be the team's own.
- Every delivery includes an **honest AI-use line** for each significant piece, for example: *"Claude drafted the parser; we rewrote the error handling."* Disclosed AI use is never penalised.
- **Never commit API keys or coupon codes** to any repository.

The full cohort rules and code of conduct are in the program document from ArQ. A short version of the code of conduct is in [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

---

## What ArQ offers

Mentorship from ArQ mentors (Build Days, online office hours on a schedule to be announced, code and safety reviews), planned NEAR AI credits for every member (to be confirmed), starter code (the ArQ Builder Kit), a completion certificate and visibility for your project through ArQ and ISTE channels.

---

## Repository layout

```
README.md                      this file
SUBMISSION_CHECKLIST.md        check before you open a PR
CODE_OF_CONDUCT.md
templates/
  milestone-plan.md            copy this for your plan
  delivery.md                  copy this for each monthly delivery
examples/
  plan-paper-pals.md           a finished example plan (made-up team)
  delivery-paper-pals-month-2.md   a finished example delivery (month 2)
  delivery-paper-pals-month-6.md   a finished example final delivery (month 6)
plans/<team-slug>.md           your plan
deliveries/<team-slug>/month-<n>.md   your monthly deliveries
.github/                       PR templates and reviewer assignments
```

## Questions?

Ask your mentor in the cohort channel, or in your PR.
