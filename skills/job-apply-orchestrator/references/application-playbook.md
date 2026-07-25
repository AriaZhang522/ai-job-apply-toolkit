# Application Playbook

Adapted from the applypilot project's playbook. Use this for LinkedIn Easy Apply and any external ATS (Greenhouse, Lever, Ashby, Workday, etc.) reached via a LinkedIn job posting's external apply link.

## Global rules

- Count only confirmed submissions (see "Submission evidence" below).
- Close each completed or skipped job's tab before moving to the next.
- Keep only tabs open that need user handoff.
- Record every outcome in the dashboard.
- Stop rather than bypass verification or guess a high-impact answer.
- For Tier B (Volume) jobs: no per-job confirmation before submit — the user has explicitly authorized this. Still never skip the submission-evidence check; "clicked submit" alone is not "submitted."
- For Tier A (Precision) jobs: never open the application flow at all. These are reserved for the user.

## Form answer defaults

- Basic fields with clear profile values fill automatically: name, email, phone, LinkedIn, location, resume upload, start date.
- Work authorization, sponsorship, compensation: fill only when the form's wording matches `candidate_profile.json` / `answer_bank.md` closely. If wording differs meaningfully, treat as a blocker → `Needs user` (do not guess).
- Voluntary self-ID / EEO questions: use the defaults in `config/answer_bank.md` (veteran: no; disability: no; Hispanic or Latino: no). Any category beyond those three defaults to "Decline to answer" / "Prefer not to say" unless the user has added an explicit value.
- Custom free-text questions: use an answer-bank pattern if one exists; otherwise draft a concise truthful answer from the candidate profile and flag it in the run summary for the user to review after the fact (Volume tier does not block on this, but it should be visible in the log).

## Resume selection on platforms with stored resumes (e.g. LinkedIn Easy Apply)

LinkedIn's Easy Apply lets you pick from resumes already stored on the account instead of uploading fresh. Never pick one by filename/size inference alone:

1. Before selecting, use the platform's "Download" or "View" option on the candidate resume to actually check its content matches the intended variant (right role framing, right bullets).
2. Only fall back to filename/size matching as a first guess to narrow candidates - always confirm by reading the actual downloaded content before finalizing the choice, especially the first time a given stored file is used this way.
3. If a downloaded verification file is created locally just to check content, delete it afterward - don't leave stray copies of resume PDFs in Downloads/.

## Account creation (external ATS)

1. Check `dashboard/accounts_registry.csv` for an existing account on this host (by domain, e.g. `boards.greenhouse.io`, `myworkday.com`, `jobs.lever.co`, `jobs.ashbyhq.com`).
2. If none exists, register using `secrets/credentials.env` (`DEFAULT_APPLY_EMAIL`, `DEFAULT_APPLY_PASSWORD`). Do not invent a different email/password.
3. If the site requires email verification, that's a `Needs user` blocker unless the user has separately authorized email-tool access to read the code.
4. After successful registration, append a row to `accounts_registry.csv`: host, email, created_date, notes. Never store the password itself outside `secrets/credentials.env`.
5. If registration itself fails (CAPTCHA, phone verification, unusual identity check), stop and log as `Blocked`.

## Low-friction preference (Volume tier)

Prefer, in order: LinkedIn Easy Apply > short external ATS forms > long enterprise ATS (Workday/Oracle) with account creation. All are in scope for Volume auto-apply per this user's rules, but if a Workday/Oracle flow is unusually long (many pages, mandatory long-form essays, video screening), treat it like a Tier A job: don't force it through — log `Needs user` instead of grinding through low-value friction.

## Automation ladder

1. Browser automation (buttons, form fields, tab handling) — first choice, fastest, best for batch work.
2. DOM + keyboard repair — Escape to close overlays, Tab/Enter, real option selection, when dropdowns misbehave.
3. Visual/computer-use control — fallback when page state is visual-only, buttons are covered, uploads are silent, or DOM state disagrees with the visible state.
4. User handoff — CAPTCHA, Cloudflare, unknown login/2FA, payment prompts, sensitive/ambiguous legal questions, missing materials.

## The common blockers

### Dropdowns that look selected but aren't
Escape to close autofill overlay → click the actual option text → keyboard navigation → visual control if still stuck → verify the field no longer reports invalid. If it repeats, log a blocker instead of burning time.

### Address / location fields
Try in order: full city+state+country → city only → state only → country full name → country abbreviation. For autocomplete fields, type and select a suggested candidate; don't submit raw free text unless the site accepts it.

### Overlay blocking Next/Review/Submit
Close the overlay (e.g. Simplify panel) → focus button + Enter → retry once → if still blocked, log a blocker.

### Submission evidence (strict)
Counts as `Submitted`: visible "Application submitted / sent / Thank you for applying", a thank-you page, or a URL pattern like `thanks`/`thank-you`/`submitted`/`confirmation`.
Does NOT count: saved job, tracker entry, "quick apply" label, autofill completion, or a clicked submit button with no visible confirmation. If ambiguous, log `Blocked: pending confirmation`, not `Submitted`.

### Login sessions
If a login page appears unexpectedly (session expired, wrong account), stop and log `Login required`. Never attempt automatic login with credentials not in `secrets/credentials.env` or the user's already-open session.

### Resume upload verification
After uploading, verify the filename shown on the page matches the intended resume variant before submitting. If verification isn't possible, log `Needs user`/`Blocked` rather than submit without a confirmed resume.

## Per-ATS notes

- **Greenhouse**: dropdown validation can be stale even when the page looks correct — re-verify visually before retrying submit. Email security codes only if the user has separately authorized email-tool access.
- **Lever**: watch for hCaptcha or a final confirmation page; count only on explicit confirmation/thank-you.
- **Ashby**: usually requires resume upload — verify before continuing.
- **Workday / Oracle / enterprise ATS**: account creation is normal here (per this user's rules, Tier B still applies), but treat unusually long multi-page flows as a value judgment — don't force through low-value friction; log `Needs user` instead.
