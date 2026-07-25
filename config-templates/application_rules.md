# Application Rules (template)

Copy this into your own private instance folder (e.g. `job-apply-system/config/application_rules.md`) and fill in your own specifics. Nothing here should contain your real name, contact info, or employment history — that belongs in `candidate_profile.json`, which should never be committed to a public repo.

## Mode

Two-tier system based on company, not the Precision/Volume opt-in the upstream `applypilot` project uses:

- **Tier A — Precision, reserved for user**: company is in `company_tiers.md`'s big-company list. Resume gets tailored via the `resume-tailor` skill + rendered through your resume pipeline. Orchestrator never opens the application flow for these — they're left `Pending` for you to submit personally.
- **Tier B — Volume, auto-apply**: everything else that passes screening. Default stable resume, no tailoring, auto-submitted by the Apply Agent with **no per-job confirmation** — only enable this if you're comfortable with that tradeoff; the safer default (and upstream applypilot's own default) is to review before every submit.

## Trigger

Manual only, recommended. Run it roughly once a day by asking for it. Avoid scheduled/cron runs unless you've validated the pipeline extensively — LinkedIn automation carries real ToS risk regardless of cadence.

## Sourcing

LinkedIn only. Search your target role families with the "Past 24 hours" filter. Do not fall back to a wider window automatically — if a day's search is thin, say so instead of silently widening it.

## Skip rules (default — adjust as needed)

- Duplicate `job_url` already in `job_pool.csv`.
- Posting appears closed/expired.
- Clearly overleveled: Staff/Principal/Director/Manager-of-managers titles, or postings requiring more years of experience than you have.
- Requires work authorization/sponsorship your candidate profile says is unsupported (only once `work_authorization` in the candidate profile is filled in — until then, treat sponsorship-restrictive postings as `Needs user`, not an auto-skip).
- Contract / agency / unpaid-internship postings, unless you say otherwise.
- Staffing/recruiting/placement agencies in general (your profile gets marketed to multiple clients rather than going to a direct employer) — this includes body-shop-style IT consulting/staffing firms that hire and place consultants at client sites, even when a specific posting looks like a direct entry-level hire with visa sponsorship.

## Blocklisted companies (never apply, regardless of fit)

Add any company you want permanently excluded here, with a one-line reason. Once you flag a company this way, the orchestrator should never ask again.

- *(example)* `Example Staffing Co.` — placement/staffing model you've decided not to work through.

## Consider (flag, don't auto-decide)

- Postings whose sponsorship/authorization wording doesn't clearly match your candidate profile.
- Roles that are a stretch on seniority or role family but otherwise strong fit.

## Account policy

- LinkedIn: your own already-authenticated browser session. Never attempt a fresh LinkedIn login.
- New third-party ATS accounts: register with your own default credentials (kept in a gitignored secrets file, never committed). Check an accounts registry before creating a duplicate account on a host already registered.

## Status classification

Same as upstream applypilot: `Submitted` (explicit confirmation evidence), `Skipped` (with reason), `Blocked` (attempted, could not safely proceed), `Needs user` (missing high-impact fact or user action), `Pending` (Tier A jobs reserved for you, or otherwise worth later review).
