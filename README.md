# INFO492-Team-8: RFI Exchange

**Week 2 thesis (original, quoted word for word):** "Our thesis is that this process can reduce median GC
first-review time by at least 25% compared with the same form completed without AI assistance, without increasing
information errors." *This process* = adding an AI review step to an existing subcontractor RFI form that checks
for missing details, unclear questions and document references before the RFI is sent to the GC. Full Week 2
document: [`docs/week2_thesis.md`](docs/week2_thesis.md).

**Final verdict: partially validated.** In our only timed test (Demo 3), the AI step cut median GC first-review
time by 31% with no information errors reaching the GC, but ten team-written drafts and two reviewers are too few
to call the 25% claim proven, and "without increasing information errors" held only because code checked the
references and a person approved every AI suggestion. Evidence matrix: [Final analysis](#final-analysis).
Paper: [Did Our Thesis Hold? (Google Doc)](https://docs.google.com/document/d/1eknEwiyR0LnnsoiUNGqNSviuXBOU2D70zPhDMnOqhtc/edit).

*Later revision (after Demo 3), reported as a finding, not as the thesis we test:* we added "and reduce follow-up
rounds to the subcontractor" and "from submission through close-out". Demo 4 did not support the follow-up part.

**Website (project overview):** https://muhamed-hashi.github.io/INFO492-Team-8/ (GitHub Pages, `index.html` · [Demo 5 section](index.html#demo5))

**Final demo (Demo 5, the culminating system), live:** https://info492-team-8.onrender.com — Demos 1–4 integrated in one app (draft through close-out). Hosting: [Hosted system](#hosted-system).

## Table of contents

| What | Where |
|---|---|
| Demo 1: finding missing details | [`team8-demo1/`](team8-demo1/) |
| Demo 2: checking drawing references | [`team8-demo2/`](team8-demo2/) |
| Demo 3: sub ↔ GC ↔ design-team RFI exchange | [`INFO492 team8 Demo3/`](INFO492%20team8%20Demo3/) |
| Demo 3: rough RFI drafts (R01–R10) and stakeholder timed review test | [`demo3/`](demo3/) |
| Demo 4 (Protect): RFI close-out, answer check, second real data set | [`INFO492 team8 Demo4/`](INFO492%20team8%20Demo4/) |
| Demo 4 stakeholder test (Nov 18): transcript, translation, per-RFI calls | [`INFO492 team8 Demo4/stakeholder_test/`](INFO492%20team8%20Demo4/stakeholder_test/) |
| Demo 5: final demo and hosted system | [Demo 5](#demo-5-final-demo) · [live app](https://info492-team-8.onrender.com) · [`index.html#demo5`](index.html#demo5) · [Hosted system](#hosted-system) |
| Final analysis: evidence matrix and verdict | [Final analysis](#final-analysis) |
| Week 2 thesis document | [`docs/week2_thesis.md`](docs/week2_thesis.md) |
| Stakeholder interview and test transcripts | [`interviews/`](interviews/) |
| LLM summary of class feedback on Demos 1–2 | [`class_feedback/`](class_feedback/) |
| Team website | [`index.html`](index.html) |

## Demo 1: finding missing details

An AI check for missing fields in an RFI before it goes to the GC.

| | Location |
|---|---|
| Code | [`app.py`](team8-demo1/app.py), [`core.py`](team8-demo1/core.py), [`static/`](team8-demo1/static/), [`scripts/`](team8-demo1/scripts/) |
| Data | [`data/`](team8-demo1/data/): simulated RFIs, answer key, drawing index; sources in [`docs/DATA_PROVENANCE.md`](team8-demo1/docs/DATA_PROVENANCE.md) |
| LLM prompts | [`prompts/review.txt`](team8-demo1/prompts/review.txt) |
| Dependencies | [`requirements.txt`](team8-demo1/requirements.txt): Python 3.10+ standard library; Google Gemini API |
| Results | [`results/`](team8-demo1/results/) |
| How to run | [`team8-demo1/README.md`](team8-demo1/README.md) |

## Demo 2: checking drawing references

Code looks up every cited sheet number in a 206-sheet drawing index; the AI judges whether each sheet fits the question and spots typos.

| | Location |
|---|---|
| Code | [`app.py`](team8-demo2/app.py), [`core.py`](team8-demo2/core.py), [`static/`](team8-demo2/static/), [`scripts/`](team8-demo2/scripts/), [`tests/`](team8-demo2/tests/) |
| Data | [`data/`](team8-demo2/data/): 24 simulated reference cases, 10 real Dett RFIs, 2 adversarial cases, drawing index, 108 source RFIs; sources in [`docs/DATA_PROVENANCE.md`](team8-demo2/docs/DATA_PROVENANCE.md) |
| LLM prompts | [`prompts/`](team8-demo2/prompts/): `reference_review.txt` (Demo 2 design), `review.txt` (Demo 1 design, used as the AI-only comparison), `review_v2.txt` |
| Dependencies | [`requirements.txt`](team8-demo2/requirements.txt): Python 3.10+ standard library; Google Gemini API (`gemini-3.5-flash-lite`); `pypdf` only to re-extract data from the addenda PDFs |
| Results, simulated cases | [`results/demo2_references/`](team8-demo2/results/demo2_references/) |
| Evaluation Lab, 10 real RFIs | [`eval/`](team8-demo2/eval/) (labels, answer key, [`RESULTS.md`](team8-demo2/eval/RESULTS.md), write-up) and [`results/demo2_real/`](team8-demo2/results/demo2_real/) |
| How to run | [`team8-demo2/README.md`](team8-demo2/README.md) |

## Demo 3: RFI exchange between subcontractor, GC and design team

A foreman's rough site message becomes a clearer RFI (draft agent, foreman approves); the GC's agents check it and watch for drawing revisions; the architect's agent orders the queue. Agents only suggest or flag; people with the right role decide. Main measure: RFIs the GC can act on without a clarification round.

| | Location |
|---|---|
| Code | [`app.py`](INFO492%20team8%20Demo3/app.py), [`agents.py`](INFO492%20team8%20Demo3/agents.py), [`protocol.py`](INFO492%20team8%20Demo3/protocol.py), [`core.py`](INFO492%20team8%20Demo3/core.py), [`static/`](INFO492%20team8%20Demo3/static/), [`scripts/`](INFO492%20team8%20Demo3/scripts/), [`tests/`](INFO492%20team8%20Demo3/tests/) |
| Data | [`data/`](INFO492%20team8%20Demo3/data/): 12 rough RFIs from real Dett RFIs (simulated wording), answer key, drawing index, addendum revisions; sources in [`docs/DATA_PROVENANCE.md`](INFO492%20team8%20Demo3/docs/DATA_PROVENANCE.md) |
| LLM prompts | [`prompts/`](INFO492%20team8%20Demo3/prompts/): `draft_agent.txt`, `check_agent.txt`, `reference_review.txt` |
| Dependencies | [`requirements.txt`](INFO492%20team8%20Demo3/requirements.txt): Python 3.10+ standard library; Google Gemini API |
| Protocol (roles, messages, escalation, audit trail) | [`docs/PROTOCOL.md`](INFO492%20team8%20Demo3/docs/PROTOCOL.md) |
| Results | [`results/demo3/`](INFO492%20team8%20Demo3/results/demo3/) and [`NOTES.md`](INFO492%20team8%20Demo3/results/demo3/NOTES.md); first run kept in [`results/demo3_v1_before_cost_fix/`](INFO492%20team8%20Demo3/results/demo3_v1_before_cost_fix/) |
| How to run | [`README.md`](INFO492%20team8%20Demo3/README.md) |
| Rough drafts and timed review plan | [`demo3/docs/demo3_rough_drafts_and_timed_review.md`](demo3/docs/demo3_rough_drafts_and_timed_review.md), data in [`demo3/data/`](demo3/data/), generator [`demo3/scripts/make_rough_drafts.py`](demo3/scripts/make_rough_drafts.py) |
| Stakeholder test results (2 GC reviewers) | [`demo3/Team 8 – Demo 3 Timed Review Test Results.pdf`](demo3/Team%208%20%E2%80%93%20Demo%203%20Timed%20Review%20Test%20Results.pdf) |

## Demo 4 (Protect): RFI close-out

Before the GC closes an RFI the architect has answered, the close-out agent checks that every drawing change the
answer promised was actually issued: code looks each sheet up in the real drawing lists attached to Dett Addenda
1–6; the AI only reads what the answer committed to, with a quote for every claim; the project manager decides
(close, keep open, or ask the architect). After professor feedback that our data was too clean, Demo 4 is evaluated
on real documents only, and adds an **answer check** (did the answer address every question, or will the RFI come
back?) tested on a second, messy public RFI log.

| | Location |
|---|---|
| Code | [`closeout.py`](INFO492%20team8%20Demo4/closeout.py), [`app.py`](INFO492%20team8%20Demo4/app.py), [`protocol.py`](INFO492%20team8%20Demo4/protocol.py), [`static/`](INFO492%20team8%20Demo4/static/), [`scripts/`](INFO492%20team8%20Demo4/scripts/), [`tests/`](INFO492%20team8%20Demo4/tests/) (42 tests) |
| Data | Real: [`addendum_drawing_lists.json`](INFO492%20team8%20Demo4/data/addendum_drawing_lists.json) (412 drawings attached to the addenda), the 108 real Dett RFIs, the public GWA RFI log ([`data/gwa/`](INFO492%20team8%20Demo4/data/gwa/), 44 items; its problem list was made with an AI tool and is a reference only). Synthetic stress tests: `closeout_cases*.json`. Sources: [`docs/DATA_PROVENANCE.md`](INFO492%20team8%20Demo4/docs/DATA_PROVENANCE.md) |
| LLM prompts | [`prompts/closeout_agent.txt`](INFO492%20team8%20Demo4/prompts/closeout_agent.txt), [`prompts/answer_check.txt`](INFO492%20team8%20Demo4/prompts/answer_check.txt) (plus the Demo 3 prompts) |
| Dependencies | [`requirements.txt`](INFO492%20team8%20Demo4/requirements.txt): Python 3.10+ standard library; Google Gemini API; `pdftotext`, `pdfplumber`, `pytesseract` only to re-extract data from PDFs |
| Protocol | [`docs/PROTOCOL.md`](INFO492%20team8%20Demo4/docs/PROTOCOL.md) |
| Results | Dett: [`results/demo4/NOTES.md`](INFO492%20team8%20Demo4/results/demo4/NOTES.md) · GWA: [`results/gwa/NOTES.md`](INFO492%20team8%20Demo4/results/gwa/NOTES.md) |
| Stakeholder test (Nov 18) | [`stakeholder_test/`](INFO492%20team8%20Demo4/stakeholder_test/README.md): GC check on 7 rough RFIs; "the AI never once made anything up", but it sent back 6 of 7 |
| How to run | [`README.md`](INFO492%20team8%20Demo4/README.md) |

Results: on the 108 real Dett RFIs the agent stopped 5 (a keyword rule stopped 13) and held two answers that promise
sheets missing from Addendum 3's drawing list. On the 44 GWA RFIs the answer check stopped 30–33: too strict.

## Demo 5: final demo

The culminating system is the live app above; Demo 5 is not a separate code base. The final demo follows the Week 2
thesis: a subcontractor's rough RFI gets the AI review step (draft agent suggests, each suggestion with a source, the
sub accepts or rejects), then the GC reviews it, then close-out checks the promised drawings.

| | |
|---|---|
| Link | https://info492-team-8.onrender.com (sign in by role; demo PINs are shown in the app) |
| Code | [`INFO492 team8 Demo4/`](INFO492%20team8%20Demo4/) (includes the Demo 3 flow unchanged) |
| Fallback | a screen recording of the same walkthrough, in case the network or the AI API fails during class |

## Hosted system

The live app runs continuously on [Render](https://render.com) from [`render.yaml`](render.yaml) (Blueprint), built
from the `INFO492 team8 Demo4` folder.

| | |
|---|---|
| Service | Render web service `team8-rfi-demo4`, `python3 app.py`, Python 3.12.7, standard library only (no pip packages) |
| Health check | `GET /health` |
| Persistent state | 1 GB disk at `/var/data`; RFIs, decisions and the audit trail in `/var/data/runtime` |
| Always-on agent | `WATCH_EVERY_SECONDS=86400`: once a day the web process releases the next Dett addendum and the code-only **watch agent** alerts on open RFIs that cite a revised sheet. It replays the six real addenda, then stays idle. No AI calls |
| AI | Google Gemini `gemini-3.5-flash-lite`; key set as a Render secret (`GEMINI_API_KEY`), never in the repo |
| Guardrails | at most 200 AI calls per day (`MAX_AI_CALLS_PER_DAY`), 15 per visitor IP (`AI_RATE_LIMIT_PER_IP`); when the limit is hit the app says so and the no-AI checklist still works |
| What agents may do | suggest and cite evidence only; no agent submits, approves, closes or commits cost or time. People decide; overrides need a written reason and are logged ([`PROTOCOL.md`](INFO492%20team8%20Demo4/docs/PROTOCOL.md)) |
| Deploy | see [Deploy on Render](INFO492%20team8%20Demo4/README.md#deploy-on-render-one-public-url) |

The team website (`index.html`) is served by GitHub Pages.

## Final analysis

Evidence matrix: each demo against the Week 2 thesis. Full argument in the paper.

| Demo | What it actually tested | What happened | Supports the thesis? |
|---|---|---|---|
| 1 | Can AI find missing fields? (mechanism, no timing) | AI 6/6 planted gaps, but a rule checklist also 6/6; AI added 2 extra flags | Neither: finding blanks does not need AI |
| 2 | Drawing references, AI alone vs code + AI | AI alone wrongly flagged 3–4 of 12 correct references per run; code + AI 12/12, 0 false flags. 10 real RFIs: agent 8–9/10, checklist 9/10 | Partly: AI alone would add errors; code lookups prevent them |
| 3 | GC first-review time with vs without the AI step (2 GC reviewers, 10 drafts) | Median 6.5 → 4.5 min (−31%); follow-ups 27 → 2; 0 errors reached the GC because the sub rejected 1 wrong suggestion and 1 false alarm; sub prep +3 min median | Yes, in a small pilot |
| 4 | Close-out on real documents; stakeholder live test | Agent stopped 5 of 108 real RFIs (rule: 13), caught missing sheets; GWA answer check stopped 30–33 of 44; live test sent back 6 of 7, nothing invented | Partly: no invented facts, but over-flagging works against the time claim |
| **Verdict** | **Partially validated** | 31% faster with 0 errors in one pilot; too small to prove; errors avoided only with code checks and human approval | |

## Stakeholder interviews

Transcripts of our interviews with construction industry stakeholders are in [`interviews/`](interviews/). Interview 1: assistant project manager at a small general contractor in St. Louis, October 2026, conducted in Chinese and translated into English ([`GC interview transcript with Kevin Chen.pdf`](interviews/GC%20interview%20transcript%20with%20Kevin%20Chen.pdf)). Demo 3 timed review test with two GC reviewers: [`demo3/`](demo3/Team%208%20%E2%80%93%20Demo%203%20Timed%20Review%20Test%20Results.pdf). Demo 4 live system test, November 18, 2026: [`INFO492 team8 Demo4/stakeholder_test/`](INFO492%20team8%20Demo4/stakeholder_test/README.md).

## Class feedback

[`class_feedback/README`](class_feedback/README) holds the LLM-generated summary of peer and TA feedback on Demos 1 and 2.

## AI assistance

The prototypes were built with AI assistance. The thesis, dataset choice, case review and reported results are the team's.

