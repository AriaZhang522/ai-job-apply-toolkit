# AI Job Apply Toolkit

Two Claude Code skills for running a structured, agent-assisted job search, plus templates for the config files each one expects. Design inherited from [applypilot](https://github.com/yvonnehe772/applypilot) (candidate profile / dashboard / screening rules / resume routing / ATS playbook pattern).

## What's here

- `skills/job-apply-orchestrator/` — searches a job board for target role families posted recently, screens each posting (years-of-experience requirements, sponsorship/citizenship restrictions, staffing-agency detection, contract-vs-direct-hire), routes high-value companies to a reserved-for-you tailored-resume path, and can auto-apply to the rest via a browser-automation "Apply Agent."
- `skills/resume-tailor/` — tailors a resume to a specific JD using a gap-severity framework (translate / reframe-and-flag / don't-fabricate), so tailoring stays honest and interview-defensible instead of generic AI-slop.
- `config-templates/` — fill these in with your own target companies, screening rules, and resume-variant mapping. **Do not commit your filled-in versions to a public repo** — they'll contain your real employment history, target companies, and file paths. Keep your real config in a gitignored private folder instead.

## Setup

1. Install both skills into your Claude Code skills directory (e.g. `~/.claude/skills/`).
2. Create a private, gitignored instance folder (not this repo) for your real config: candidate profile, filled-in versions of the templates above, dashboard CSVs, and any credentials for auto-creating ATS accounts. Never commit real personal data, credentials, or application history anywhere public.
3. Start with a lead-finding-only trial: find a handful of jobs, classify them, update your dashboard, and don't open any application flow yet. Validate the pipeline before trusting it to auto-apply.

## Explicit tradeoffs you should decide for yourself

- **Automated LinkedIn search/apply is against LinkedIn's own Terms of Service** and carries real risk of account restriction, independent of how careful the automation is. This is a risk to your own account that only you can decide to accept.
- Upstream `applypilot`'s default is to stop and ask before every final submit. These skills support removing that per-job confirmation for a "Volume" tier of applications — that's a real tradeoff between speed and control, not a free upgrade. Decide deliberately; don't just take the fastest default.
- Never let an agent guess legal/visa/compensation/identity facts. Every truthfulness and safety boundary in `references/safety-and-boundaries.md` applies regardless of which tier a job is in.

## Credit

Design adapted from [yvonnehe772/applypilot](https://github.com/yvonnehe772/applypilot).
