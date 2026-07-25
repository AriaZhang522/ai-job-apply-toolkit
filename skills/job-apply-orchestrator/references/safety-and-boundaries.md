# Safety and Boundaries

## Truthfulness (never overridden by any tier)

Do not fabricate or alter: legal name, work authorization, sponsorship needs, employment history, degree/school/dates, compensation history, portfolio/work samples, or voluntary self-ID answers. If unsure, mark `Needs user` — do not guess. This applies identically to Tier A and Tier B.

## Browser automation boundaries

Allowed: reading public job pages, filling forms with profile-provided facts, uploading profile-provided resumes, registering a new ATS account with the credentials in `secrets/credentials.env`, recording outcomes.

Always stop / hand off for: CAPTCHA, hCaptcha, reCAPTCHA, Cloudflare or other anti-bot checks; unknown login/2FA; payment or subscription prompts; camera/microphone/location permission prompts; missing resume/portfolio/video/writing-sample materials; any legal/identity/employment/compensation question whose wording doesn't clearly match the candidate profile or answer bank.

These boundaries are not relaxed by the "no per-application confirmation" rule — that rule removes a *review step before submit*, not these hard stops.

## Submission counting

Only count an application as `Submitted` after explicit confirmation evidence (see application-playbook.md). A clicked submit button with no confirmation is `Blocked: pending confirmation`.

## Credentials and personal data

- `secrets/credentials.env` holds the default ATS account email/password. It is gitignored and chmod 600. Never print its contents into a shared/public file, a committed dashboard row, or `accounts_registry.csv`.
- `config/candidate_profile.json`, `dashboard/*.csv`, `secrets/`, and `tailored_notes/` all contain real personal data or application history and are gitignored. Only the skeleton files (this SKILL.md, references, empty CSV headers, templates) are safe to ever share or commit publicly.
- Never publish real resumes, phone numbers, addresses, application history, browser sessions/cookies, OTPs, or the credentials file anywhere outside this local machine.

## LinkedIn terms of service

Automated search and Easy Apply on LinkedIn is against LinkedIn's own Terms of Service and carries a real risk of account restriction, even though it's the user's own account and the user has explicitly authorized it. This has been flagged to the user; proceed under their explicit instruction, but if LinkedIn itself presents an anti-automation checkpoint (CAPTCHA, "unusual activity," temporary restriction), treat it as a hard stop (see Browser automation boundaries) — do not attempt to work around it.

## User responsibility (unchanged from upstream applypilot)

The user remains responsible for: truthfulness of all materials, compliance with job board / employer terms, handling human verification (CAPTCHA/2FA/login), and deciding which companies belong in `config/company_tiers.md`. This orchestrator makes the workflow more structured and less manual; it does not remove that responsibility.
