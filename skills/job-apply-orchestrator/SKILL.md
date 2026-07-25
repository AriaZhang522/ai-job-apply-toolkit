---
name: job-apply-orchestrator
description: "Daily LinkedIn job-search-and-apply orchestrator for Yuyan. Use when the user asks to run job applications, find jobs, apply to jobs, '投递', 'run apply-jobs', or otherwise trigger a daily job-hunt pass. Searches LinkedIn for roles posted in the last 24h across Applied AI Engineer / AI Engineer / SDE / Backend Engineer / MLE, decides per-company whether to tailor the resume, and routes each job to either a reserved-for-user queue or an auto-apply agent."
---

# Job Apply Orchestrator

State and private data live in `~/Desktop/job-apply-system/` (candidate profile, rules, dashboard CSVs, credentials, tailored resumes). This SKILL.md is the reusable logic; that folder is the user's private instance data. Never copy real personal data (name, phone, resume content, credentials, application history) out of that folder into any shared/public location.

Design inherited from the OSS `applypilot` project (candidate profile / dashboard / screening rules / resume routing / ATS playbook pattern), adapted to this user's explicit rules below — most importantly, **this user has explicitly opted out of per-application confirmation for the Volume tier** (see "Deviation from upstream defaults").

## Before any run

1. Read `~/Desktop/job-apply-system/config/candidate_profile.json`. If any field under `work_authorization`, `compensation`, `current_location`, or `candidate.phone` is still `"TBD"`, stop and ask the user for it before applying (never guess legal/visa/compensation/identity facts). Lead-finding (search + classify, no applications) may still proceed with TBD fields.
2. Read `config/application_rules.md`, `config/company_tiers.md`, `config/resume_routing.md`, `config/answer_bank.md`.
3. Read `dashboard/job_pool.csv` to know what's already been found/applied (dedupe by `job_url`).

## Roles to search (LinkedIn only, last 24h)

Applied AI Engineer, AI Engineer, SDE / Software Development Engineer, Backend Engineer, MLE / Machine Learning Engineer — and close synonyms of these. Use LinkedIn's date-posted filter for "Past 24 hours". If a daily run finds too few results, it's fine to note that in the summary; do not silently expand to 48h+ without telling the user (this differs from upstream applypilot's default 24h→48h fallback, since this user wants a strict daily 24h cadence).

## Step 1 — Find and screen (Orchestrator)

For each job found:
- Skip if `job_url` already in `job_pool.csv`.
- Skip per `config/application_rules.md` skip rules (closed posting, obvious seniority mismatch, unsupported work auth, etc.) — record `Skipped` with reason.
- Otherwise classify the company against `config/company_tiers.md`:
  - **Tier A (named big company list)** → Precision path. Do not auto-submit this one — see Step 2.
  - **Tier B (everything else that passes screening)** → Volume path. Auto-apply — see Step 3.

Record every found job in `job_pool.csv` with tier, status, and next action, regardless of outcome.

## Step 2 — Precision path (Tier A — reserved for user)

1. Invoke the `resume-tailor` skill with the job's JD text and **all three real resume PDFs** listed in `config/resume_routing.md` as the combined fact base (not just `~/Desktop/resume-tailor/data/sample_resume_content.json`, which is one older snapshot). Apply the scope-coherence rule in `resume_routing.md`: recombine facts across the three toward the JD's framing, but keep each experience block's depth proportional to what one person plausibly did in that stint. Get back its four sections (Tailored Resume, Change Log, Follow-up Questions, Consistency Check).
2. Convert the "Tailored Resume" bullets/Skills into the JSON schema `~/Desktop/resume-tailor/data/sample_resume_content.json` uses (`work_experience[].bullets`, `skills{}`), and save it as `~/Desktop/resume-tailor/data/<Company>_<YYYY-MM-DD>.json`.
3. Render it: `cd ~/Desktop/resume-tailor && python app.py --content data/<Company>_<YYYY-MM-DD>.json`. This validates one-page + 2-3 lines/bullet and produces `outputs/generated_resume.pdf`. Copy that PDF to `~/Desktop/job-apply-system/tailored_notes/<Company>_<YYYY-MM-DD>_resume.pdf` before the next render overwrites `outputs/`.
4. Save the Change Log + Follow-up Questions + Consistency Check as `~/Desktop/job-apply-system/tailored_notes/<Company>_<YYYY-MM-DD>_notes.md` so interview prep context isn't lost.
5. Mark the job `Pending` in `job_pool.csv` with the tailored resume path in `resume_variant`. **Do not open the application flow or submit.** This is reserved for the user to apply personally.

## Step 3 — Volume path (Tier B — Apply Agent)

For each Tier B job, spawn an **Apply Agent** (a sub-agent call, or act in this capacity directly) to execute the application per `references/application-playbook.md`, using:
- The default stable resume from `config/resume_routing.md` for the job's role family (no tailoring).
- Profile facts and answer-bank wording from `config/candidate_profile.json` / `config/answer_bank.md` for form fields.
- No per-job confirmation before submit (explicit user instruction — see deviation note below). Still only count `Submitted` on explicit confirmation evidence (see playbook).

Channel handling:
- **LinkedIn Easy Apply**: fill directly, attach the routed resume, submit, verify confirmation text.
- **External ATS redirect** (Greenhouse, Workday, Lever, Ashby, etc.): check `dashboard/accounts_registry.csv` for an existing account on that host.
  - No account yet → register one using `secrets/credentials.env` (`DEFAULT_APPLY_EMAIL` / `DEFAULT_APPLY_PASSWORD`). Record the new account in `accounts_registry.csv` (host, email, created_date) — never write the password into any tracked/dashboard file.
  - Fill EEO/self-ID questions using the defaults in `config/answer_bank.md` (veteran: no; disability: no; Hispanic/Latino: no; broader race/gender: decline unless the user has since specified otherwise).
  - Same submission-verification rule as LinkedIn.

The Apply Agent reports one final outcome per job back to the orchestrator: `Submitted` (with evidence), `Blocked` (with exact blocker), or `Needs user`.

## Step 4 — Supervisor escalation

When an Apply Agent reports `Blocked`, the orchestrator (acting as supervisor) does not immediately give up:
1. Re-attempt using the automation ladder in `references/application-playbook.md` (dropdown/overlay/address repair, one retry).
2. If still blocked, spawn a fresh troubleshooting sub-agent scoped to just that one blocker (exact field, exact error, exact screenshot/DOM state) to attempt a fix using visual/computer-use control as a fallback.
3. If that also fails, stop — log to `dashboard/blocker_queue.csv` with root cause and suggested next step, and leave the job `Blocked` or `Needs user` in `job_pool.csv`. Never bypass CAPTCHA, Cloudflare, 2FA, or an unknown login.

## Step 5 — Record and summarize

Update `dashboard/job_pool.csv`, `dashboard/application_log.csv` (Volume-tier attempts only), `dashboard/blocker_queue.csv`, and `dashboard/daily_dashboard.csv` every run. End every run with a short summary: found / auto-applied / reserved-for-you (Tier A, resume ready) / blocked-needs-you, and where the tailored resumes for Tier A landed.

## Deviation from upstream applypilot defaults (explicit user choices)

- Upstream default is "always stop before final submit." **This user has explicitly overridden that for Tier B (Volume) jobs** — no per-application confirmation, submit directly once screened. Tier A (Tier company list) is still never auto-submitted — it's reserved for the user by design, not by a confirmation prompt.
- Upstream default freshness fallback is 24h→48h. This user wants strict 24h only, once a day, on request (no scheduled/cron runs).
- Upstream default voluntary self-ID is blank/decline. This user has given explicit truthful defaults for veteran/disability/Hispanic-or-Latino (see `config/answer_bank.md`) — use those instead of leaving blank. Anything beyond those three (e.g. detailed race category, gender) still defaults to decline/prefer-not-to-say unless the user adds it explicitly.
- Never overridden, regardless of tier: truthfulness rules, never fabricate experience/metrics, never bypass CAPTCHA/2FA/login, only count explicit confirmed submissions, never guess legal/visa/compensation facts.

## References

- `references/application-playbook.md` — browser/ATS mechanics: dropdowns, address matching, resume upload verification, submission-evidence rules, per-ATS notes (Greenhouse, Lever, Ashby, Workday), account creation.
- `references/safety-and-boundaries.md` — truthfulness rules, browser automation boundaries, what must always hand off to the user.
