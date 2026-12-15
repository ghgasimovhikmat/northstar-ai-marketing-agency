<div align="center">

# Northstar AI Marketing Agency

**8 AI employees that do the marketing work, and 1 AI project manager that tells the owner every day what got done and what needs them.**

![Agency](https://img.shields.io/badge/agency-AI%20Marketing-E76F51?style=flat-square)
![Employees](https://img.shields.io/badge/AI%20employees-8-2A9D8F?style=flat-square)
![Routines](https://img.shields.io/badge/scheduled%20routines-61-4A6FA5?style=flat-square)
![Tests](https://img.shields.io/badge/bridge%20checks-24%20%2B%207%20passing-14532D?style=flat-square)
![Node](https://img.shields.io/badge/node-%E2%89%A518-14213D?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)

Built on the open source [ai-employees](https://github.com/markfulton/ai-employees) kits.

<img src="docs/img/dash-1-top.png" alt="Dashboard: 34 of 38 routines done, 3 items need the owner" width="860">

</div>

---

## The idea

A small business needs research, content, ads, launches, support and sales follow-up. Hiring someone for each role is expensive, and AI tools tend to run alone with nobody checking them. The worst failures are **silent**: a job simply stops, and nobody notices until it matters.

This project sets up a full marketing agency as a team of 8 AI employees. One of them, the **Project Manager**, supervises the other seven. It reads their run logs, writes every task to a **Google Sheet ledger**, and sends the owner a **daily email brief** that says what got done and what needs them.

> Nothing is sent, posted or spent until the owner approves that channel. Employees draft and stage work. The Project Manager only reads, and never writes into another employee's folder.

## The team

| # | Role | Kit | What it does | Routines |
|---|---|---|---|---|
| 1 | **Project Manager** | `chief-of-staff` | Audits the other 7, keeps the ledger, emails the daily brief | 7 |
| 2 | Lead Researcher | `seo-employee` | SEO and AI-answer (AEO) research, one article a weekday | 8 |
| 3 | Content Writer | `social-media-employee` | Posts and replies in the brand voice, held for approval | 7 |
| 4 | Performance Analyst | `ad-manager-employee` | Ad account reads, weekly change list, never spends alone | 7 |
| 5 | Campaign Builder | `gtm-engineer` | Launch plan, outreach queue, weekly scoreboard | 8 |
| 6 | Technical Auditor | `web-dev-employee` | Site crawls, small fixes on a branch, dependency review | 8 |
| 7 | Support Triage | `customer-satisfaction-employee` | Inbox sweep, replies drafted hardest first, churn flags | 9 |
| 8 | Outbound Strategist | `sales-employee` | Target accounts, first-touch drafts, follow-ups, pipeline review | 7 |

The one-page plan with every mapped routine is in [`deliverables/Agency-Plan.pdf`](deliverables/Agency-Plan.pdf).

## How it works

```mermaid
flowchart LR
  subgraph E["7 AI employees"]
    A1[Lead Researcher]
    A2[Content Writer]
    A3[Performance Analyst]
    A4[Campaign Builder]
    A5[Technical Auditor]
    A6[Support Triage]
    A7[Outbound Strategist]
  end
  E -->|each run writes one line| L[(runlog.jsonl per employee)]
  L -->|read only| PM[Project Manager]
  PM --> B1[Bridge 1: ledger sync]
  PM --> B2[Bridge 2: daily brief]
  B1 --> S[(Google Sheet ledger)]
  B2 --> M[Owner's inbox]
```

1. **Employees work** on a schedule and write one record per run to their own `runlog.jsonl`.
2. **The Project Manager reads** all 8 logs and works out what was due that day, what ran, and what left no record.
3. **Bridge 1** appends one row per task to the Google Sheet: `Timestamp | Agent Name | Task Performed | Output Status`. Re-running never duplicates a row.
4. **Bridge 2** emails a scannable brief: the scoreboard first, then **Needs you** with the next step for each item, then team status.
5. It catches **failed jobs, expired logins and silent stops**. A routine that was due and left no record is flagged, because silence is how a stopped job hides.

<table>
<tr>
<td width="50%"><img src="docs/img/dash-2-needs.png" alt="Needs you list"></td>
<td width="50%"><img src="docs/img/dash-3-team.png" alt="Team status chart"></td>
</tr>
<tr>
<td align="center"><sub>Needs you: an expired login, a repeat failure and a silent stop, each with a next step</sub></td>
<td align="center"><sub>Team status: every employee's routines by outcome</sub></td>
</tr>
</table>

## Quick start (no accounts needed)

Needs [Node.js](https://nodejs.org) 18 or newer. There is nothing to install.

```bash
node bridges/team.mjs                                   # the 8 employees and their install receipts
node bridges/selftest.mjs                               # 24 checks: service account auth, Sheets append, SMTP
node bridges/selftest-apps-script.mjs                   # 7 checks: runs the real Apps Script code
node bridges/run-daily.mjs --local --for 2026-11-20     # builds the ledger and the email as local files
```

Then open `ledger/ledger.csv` and `outbox/brief-2026-11-20.html`.

## Go live: Google Sheet and daily email (about 5 minutes)

The easiest route is one small Google Apps Script pasted into your own Sheet. It appends the ledger rows **and** emails you the brief, with no Google Cloud project, no key file and no app password.

1. Create a Google Sheet. **Extensions > Apps Script**, paste [`bridges/apps-script/Code.gs`](bridges/apps-script/Code.gs), and set your own token.
2. **Deploy > New deployment > Web app**, execute as **Me**, access **Anyone**. Copy the `/exec` URL.
3. Copy `.env.example` to `.env` and set `SHEET_WEBHOOK_URL` and `SHEET_WEBHOOK_TOKEN`.
4. Run `node bridges/run-daily.mjs`. The Sheet fills and the email arrives.
5. Schedule it: [`run/crontab.example`](run/crontab.example) (macOS, Linux) or [`run/pm-daily-bridge.cmd.example`](run/pm-daily-bridge.cmd.example) (Windows Task Scheduler), weekdays at 17:30.

Full steps, plus the service account option: [`docs/GOOGLE-SETUP.md`](docs/GOOGLE-SETUP.md).

> **Live ledger:** _add your Google Sheet link here_

<div align="center">
<img src="docs/img/ledger-preview.png" alt="The ledger with four columns" width="860">
<br><sub>The ledger. This is a preview of <code>ledger/ledger.csv</code>, the same rows the bridge appends to the Sheet.</sub>
</div>

## What is in this repo

```
employees/<slug>/.installed.json   install receipt of each hired employee (8 of them)
agency.config.json                 which kit plays which agency role, and the task names
bridges/
  run-daily.mjs                    the one command to schedule: ledger sync, then email
  pm-ledger-sync.mjs               bridge 1: run logs to Google Sheet and ledger.csv
  pm-daily-brief.mjs               bridge 2: day audit to email (and outbox/*.eml)
  apps-script/Code.gs              paste into your Sheet: appends rows and emails the brief
  lib/                             fleet audit, Sheets client, Apps Script client, SMTP, brief builder
  selftest.mjs, selftest-apps-script.mjs
demo/                              seeded demo records, dashboard source, video scripts
deliverables/                      plan PDF, both slide decks, demo videos
docs/                              setup guide, recording plan, upstream finding, checklist
run/                               cron and Windows Task Scheduler launchers
```

## How the 8 employees were set up

Each employee was hired with the repo's own installer, which copies the kit, runs its self-tests and writes the `.installed.json` receipt:

```bash
npx ai-employees hire seo-employee --to ./employees/seo-employee
```

The receipt records the kit version and a hash of every kit file, so a later upgrade can tell your edits from the kit's changes and never overwrite yours.

## What is real and what is demo

| Part | Status |
|---|---|
| 8 hires, `.installed.json`, kit self-tests | Real, made by the repo's own installer |
| The bridges and the audit logic | Real code, verified by 24 + 7 automated checks |
| Google Sheet and inbox delivery | Verified against **mock** Google and SMTP servers. Live delivery needs your own account (see above) |
| Run records in the ledger and the brief | **Demo data.** `demo/seed-demo-runs.mjs` wrote 166 records through each kit's own validator. Every note starts with `[demo-seed]` |
| The 3 problems in the demo | **Planted on purpose** to prove the audit works |
| Dashboard and videos | Built from the demo data |

To switch to real data: `node demo/seed-demo-runs.mjs --reset`, set `"demo_data": false` in `agency.config.json`, then open Claude Code in each `employees/<slug>/` folder and say "install the `<role>` from this folder".

## A bug found in the upstream kit

In `ai-employees` 1.11.0 the SEO kit's `runlog.mjs` does not accept its own eighth routine, `seo-answer-visibility`, so that routine cannot log its run. It is patched in this copy only, recorded in `employees/seo-employee/improvements/CHANGELOG.md` and written up in [`docs/UPSTREAM-FINDING.md`](docs/UPSTREAM-FINDING.md).

## Deliverables

| What | Where |
|---|---|
| 1-page agency plan | [`deliverables/Agency-Plan.pdf`](deliverables/Agency-Plan.pdf) |
| Technical deck, 14 slides | [`deliverables/Northstar-AI-Agency.pptx`](deliverables/Northstar-AI-Agency.pptx) |
| Speaking deck, 10 slides | [`deliverables/Northstar-Presentation.pptx`](deliverables/Northstar-Presentation.pptx) |
| Videos (captions, replays) | [`deliverables/`](deliverables) |
| Submission checklist | [`docs/SUBMISSION-CHECKLIST.md`](docs/SUBMISSION-CHECKLIST.md) |

## Credits and license

The employee kits are from [markfulton/ai-employees](https://github.com/markfulton/ai-employees), MIT licensed, copyright Mark Fulton. The bridges, role mapping, dashboard, decks and docs in this repo are this project's own. See [`LICENSE`](LICENSE).

Course reference reading: [awesome-llm-apps](https://github.com/shubhamsaboo/awesome-llm-apps) and [awesome-llm](https://github.com/hannibal046/awesome-llm).
