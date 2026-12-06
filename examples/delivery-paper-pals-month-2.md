# Delivery: Paper Pals, Month 2

> **This is an example.** Paper Pals is a made-up team, so you can see what a finished monthly delivery looks like.
> Start your own from [`templates/delivery.md`](../templates/delivery.md), not from this file. The matching plan is [`plan-paper-pals.md`](plan-paper-pals.md), and the final delivery is [`delivery-paper-pals-month-6.md`](delivery-paper-pals-month-6.md).

## Team and month

| | |
|---|---|
| **Team** | Paper Pals |
| **Month** | 2 |
| **Team repository at the delivered commit or tag** | https://github.com/example/paper-pals/tree/v0.2 |

## Deliverables

All file paths below are in our team repository at the tag above.

| # | Deliverable | Where (file or link) | How to test |
|---|---|---|---|
| 0a | Licence (month 2 only) | `LICENSE` (MIT) | The file is in the repository root |
| 0b | Documentation | `README.md`: new "Setup" and "Run" sections for Windows and macOS | Follow the README on a fresh laptop; `streamlit run app.py` opens the page |
| 0c | Testing guide | `tests/test_tools.py`, `TESTING.md` | Run `pytest`: 9 tests pass, covering `fetch_paper`, `split_sections` and bad links |
| 0d | Short write-up | https://example.com/paper-pals-month-2 (your post's link goes here) | Read the post |
| 0e | Decision notes | `docs/decisions/001-mcp-tools.md`, `docs/decisions/002-small-local-model.md` | Read the notes |
| 1 | Paper summary | `agent.py`, `server.py` | Run `python agent.py https://arxiv.org/abs/1706.03762`: every claim in the summary names the section it came from |
| 2 | Simple web page | `app.py` | Run `streamlit run app.py`, paste a link, and the summary appears in about 40 seconds on our laptops |

## Changes from the plan

We use `llama3.2:3b` for local development instead of an 8B model, because two of us have 8 GB laptops and the 8B model was too slow to work with. Summaries are a little rougher, so we'll check quality on the NEAR AI model in month 3. Decision note 002 explains this.

## What's blocked

Papers with a two-column PDF layout sometimes split into the wrong sections, so a claim can cite the wrong section. It happens on about 1 in 5 papers. We'd like 10 minutes at Build Day to ask how other teams parse PDFs.

## AI use

- Claude helped us write the first version of `split_sections`; we rewrote the section-heading detection ourselves after it failed on two-column papers.
- Cursor autocompleted most of the Streamlit page.
- We wrote the decision notes and the tests ourselves.
