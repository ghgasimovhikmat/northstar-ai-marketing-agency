# Submission checklist

Dashboard (live web page, sample data): https://claude.ai/artifact/RCSnosvZpqqye3ZKkq6F79
GitHub repo: https://github.com/ghgasimovhikmat/northstar-ai-agentic  (check it is public and shows README.md and bridges/)

| # | Requirement | File or link | Status |
|---|---|---|---|
| 1 | Agency plan, 1 page | `deliverables/Agency-Plan.pdf` | Done |
| 2a | Live Google Sheet link | Your Sheet link goes here: ______ | **You must create it** (`docs/GOOGLE-SETUP.md`, Option A, about 5 minutes) |
| 2b | Confirmation emails from your inbox | Screenshots go here | **You must send it** (`node bridges/run-daily.mjs`) |
| 2c | Web dashboard (extra) | link above | Done (sample data) |
| 3 | Code on GitHub with `.installed.json` and bridges | repo link above | Push, then verify |
| 4 | Screen recording | `docs/RECORDING.md` | **You must record it**. Replay videos are backups only |
| 5 | PowerPoint | `deliverables/Northstar-AI-Agency.pptx` (technical), `Northstar-Presentation.pptx` (speaking) | Done |

## Videos (backups, not screen captures)
- `deliverables/northstar-demo.mp4`: replay of the terminal run.
- `deliverables/northstar-demo-presentation.mp4`: 87 second walkthrough with captions. Script: `docs/VIDEO-NARRATION.md`.

## Disclose
The run records are seeded sample data (every note starts with `[demo-seed]`). The installs, bridges, audit logic and 24 tests are real. The Sheet and email bridges are tested against mock servers until your accounts are connected.

## Order to finish
1. Create the Sheet and Gmail app password, fill `.env`, run `node bridges/run-daily.mjs --for 2026-11-20`.
2. Screenshot the Sheet and the email in your inbox.
3. Record your screen while doing step 1 again, or while showing it working.
4. Push to GitHub and confirm the repo is public.
5. Put the Sheet link and screenshots in your submission form.
