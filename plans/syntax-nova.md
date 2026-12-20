# Milestone Plan: Syntax Nova

## Team

| | |
|---|---|
| **Team name** | Syntax Nova |
| **Track** | Open Innovation |
| **Team lead** | Aditya (`@aditya55-tech`) |
| **Team repository** | https://github.com/aditya55-tech/syntax-nova-scheme-navigator |
| **Ideathon presentation** | https://drive.google.com/drive/folders/1uKVdCzdH3nwCcxpkxJXI0_etVoKwh_T1?usp=sharing |

| Member | GitHub handle |
|---|---|
| Aditya (lead) | `@aditya55-tech` |
| Shubhra Bharti | `@shubhrab29` |

## Overview

**The problem:** Families who qualify for government welfare schemes often never claim them. There are thousands of central and state schemes, each with its own eligibility rules, mostly written in English or formal Hindi. Even registering is hard: e-Shram has over 31 crore registrations, but its 20 linked schemes sit across 11 ministries, and over 80% of registrations needed assisted help at common service centres, which often charge ₹20 to ₹30 for a free service. Documents are the most common reason applications stall.

**Who the users are:** Low-income families in Navi Mumbai and nearby Raigad villages who speak Marathi or Hindi and use WhatsApp: small farmers, informal workers, homemakers and first-generation students. A second user is the volunteer (NSS student or NGO worker) who reviews and approves what the agent prepares.

**Why it matters:** Portals like myScheme list schemes, and chatbots like Jugalbandi answer questions, but nobody does the last mile. Our agent asks a few questions by voice, finds every scheme the family qualifies for with the exact rule and source, collects documents, pre-fills the forms and follows up, with a human approving every outbound action.

## Project details

**Tech stack:** Python; the ArQ Builder Kit's MCP starter (LangGraph agent plus a FastMCP tool server); Ollama (`llama3.1:8b`) for development; a NEAR AI Cloud TEE-hosted model with tool calling (for example `z-ai/glm-5.3-flash`) for demos and the pilot; IronClaw sandbox policies for tools; WhatsApp Cloud API (Meta test number in development); Bhashini for speech-to-text, text-to-speech and translation (Sarvam as fallback); SQLite for scheme rules, masked profiles and the audit log; API Setu DigiLocker sandbox; Tesseract OCR; pypdf for form filling; Streamlit for the volunteer dashboard.

**Architecture:**

```
Citizen (WhatsApp voice/text)
   │
   ▼
Channel layer: WhatsApp webhook + Bhashini speech/translation
   │
   ▼
Agent (LangGraph, max 15 steps, 3 retries per tool)
LLM: Ollama in dev / NEAR AI TEE model for demos and pilot
   │  tool calls (MCP, each tool in an IronClaw sandbox with a domain allowlist)
   ├──► check_eligibility   rules engine over scheme JSON rules (deterministic, not the LLM)
   ├──► get_documents       DigiLocker sandbox pull + photo OCR + mismatch checks
   ├──► fill_form           pre-filled PDF forms + submission pack
   └──► schedule_reminder   deadlines, renewals, grievance drafts
   │
   ├──► Data store: masked profiles, consent records, scheme rules + sources, audit log
   └──► Volunteer dashboard (Streamlit): every reminder and submission pack waits for approval; /pause off switch
```

The LLM only asks questions and explains results. Eligibility is decided by tested rules code, and every result cites the official source.

**Data and tools:** Scheme rules come from official guideline PDFs and myScheme pages, stored with source URL and last-verified date. Tools: `check_eligibility`, `get_documents`, `fill_form`, `schedule_reminder`. **Personal data is involved** (age, income band, caste category, Aadhaar, documents). Until the month 4 pilot we use only synthetic profiles and dummy or sandbox documents. In the pilot, personal data is processed only by local or NEAR AI TEE-hosted models, Aadhaar is masked to the last 4 digits, documents are deleted 30 days after use, and every user gives consent first and can delete their data at any time.

**Mockups (optional):** A WhatsApp chat: the user sends a voice note, answers up to 8 short questions, receives a ranked family plan with amounts and sources, then a document checklist and a pre-filled form summary read back by voice.

## Out of scope

- Submitting applications to live government portals on the user's behalf. We prepare a submission pack; a human submits.
- Asking for or storing OTPs, PINs, passwords or bank credentials, or handling any money.
- Production DigiLocker access (sandbox only during the cohort).
- States other than Maharashtra (central schemes are covered) and languages beyond Marathi, Hindi and English.
- Legal advice or guaranteeing that a benefit will be approved.
- Presenting itself as an official government service. The bot always says it is an independent AI helper.

## Standard deliverables

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 0a | Licence | MIT, added in month 2 | `LICENSE` file present |
| 0b | Documentation | README with setup and run steps for Windows and macOS, including Ollama, `.env.example` and the WhatsApp test number, kept up to date as features are added | A mentor follows the README on a fresh laptop and chats with the agent |
| 0c | Testing guide | `pytest` tests for every MCP tool, the eligibility engine and the step limit, plus `TESTING.md`; new features get new tests | A mentor runs `pytest` and every test passes |
| 0d | Short write-up | A short monthly post in `docs/updates/` (also shared on LinkedIn): what we built and one thing we learned | Post linked in the delivery report |
| 0e | Decision notes | One note per significant choice in `docs/decisions/`, written by the team: what we chose, what we rejected, why, and the trade-off | Notes present in the repository |

## Deliverables by month

### Month 2: Core agent

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Eligibility interview | On the WhatsApp test number, a user answers by Hindi or Marathi voice note or text; the agent builds a profile in 8 questions or fewer | Mentor sends a voice note; the profile is complete in 8 questions or fewer and shown in the log |
| 2 | Rules engine | 15 schemes encoded as JSON rules with source URL and last-verified date; matching is deterministic code, not the LLM | `pytest` on 50 synthetic profiles: at least 95% match the expected answers |
| 3 | Family plan | A ranked list of matched schemes with benefit amount, the rule that matched, the source link and a document checklist | Run on 3 personas the mentor gives; every scheme shows its rule and source |

### Month 3: Safe and private

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Private model | `LLM_BACKEND=nearai` switches to a NEAR AI TEE-hosted model with no code change; attestation check shown in the dashboard | Run with the flag; logs show the TEE model and the attestation result |
| 2 | Consent and data minimising | Consent message before collecting data; Aadhaar masked to the last 4 digits; "delete my data" works by voice or text | Send a full Aadhaar number: logs and database show it masked. Send "delete my data": the record is gone (a test proves it) |
| 3 | Loop limits and off switch | Max 15 steps and 3 retries per tool; on repeated failure the agent stops and alerts a volunteer; `/pause` stops all outbound actions | A planted failing tool stops within the limits and raises an alert; after `/pause` no message is sent |
| 4 | Sandboxed tools | IronClaw policies with domain allowlists for the document, OCR and form tools | A test where a tool calls a non-allowlisted domain is refused |
| 5 | Human approval queue | Streamlit dashboard; no reminder or submission pack is sent without volunteer approval; every action is in the audit log | Trigger a reminder: it waits in the queue until approved, and the log records who approved it |

### Month 4: Real-world testing

<!-- Gate 2 safety check with our mentor before the pilot. -->

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Family pilot | After the Gate 2 safety check and with written consent, 20 to 30 families in Navi Mumbai or Raigad use the agent with NSS or NGO volunteers | Testing report covering every session: what worked, what failed, and cost per task |
| 2 | Document agent | DigiLocker sandbox pull plus photo OCR for Aadhaar, income certificate and bank passbook, with name and date mismatch checks | Run on 5 sample document sets (sandbox and dummy); every planted mismatch is flagged |
| 3 | Top 3 fixes | Fix the three biggest problems the pilot found | Each fix is linked to its pilot finding; the original failing case now passes a test |

### Month 5: Improve and deploy

| # | Deliverable | Specification | How to verify |
|---|---|---|---|
| 1 | Form pre-fill | Pre-filled PDFs for 3 schemes and a submission pack, read back to the user by voice before volunteer approval | Mentor runs a persona end to end and gets a correct, filled PDF |
| 2 | Follow-up agent | Deadline and renewal reminders, and a CPGRAMS grievance draft for a stalled application, all through the approval queue | With a fast-forwarded test clock, the reminder appears in the queue and a grievance draft is generated for a stalled case |
| 3 | More coverage | 30 schemes; English added as a third language | `pytest` on 150 profiles at 97% or better; demo in English |
| 4 | Deployed | Hosted bot running on the TEE model; the mentor can message it from their own phone | Mentor sends a message and completes the interview |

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
