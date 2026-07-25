# Resume Routing (template)

Copy this into your own private instance folder and fill in your own file paths and framings. Replace every example below with your real setup — none of it should reference a real employer, school, or contact detail once filled in for your own use (keep those out of anything you might ever commit to a public repo).

## Fact base

If you have multiple resume variants that recombine the same underlying experience into different framings (e.g. one leaning ML/model-training, one leaning backend/systems, one leaning data-pipeline/retrieval), document that here — which variant emphasizes what, and why. This mirrors the "one job → three experiences" idea from the `resume-tailor` skill: a single real internship or job often contains multiple legitimately separable sub-stories depending on which JD you're answering.

| Variant | File | Framing |
|---|---|---|
| *(example)* MLE-leaning | `~/path/to/resume_variant_mle.pdf` | Emphasizes model training/fine-tuning/eval. |
| *(example)* Backend-leaning | `~/path/to/resume_variant_backend.pdf` | Emphasizes backend/systems engineering. |
| *(example)* Data/retrieval-leaning | `~/path/to/resume_variant_retrieval.pdf` | Emphasizes data pipeline/retrieval engineering. |

### Editable sources

List which variant has a confirmed editable source (DOCX/Markdown/Pages/Google Docs) versus PDF-only. Tailoring works much better from an editable source — see the resume-tailor skill's own guidance on this.

### Platform-stored resume mapping (e.g. LinkedIn Easy Apply)

If your job board stores its own copies of your resumes separately from your local files, keep a verified mapping here (which stored filename = which variant/framing) — **verify each one once by downloading and reading its actual content**, never assume by filename or file size alone. See the application playbook's "Resume selection on platforms with stored resumes" rule for why this matters.

### Hard rule: never edit source files in place

**Never modify your resume PDFs or editable sources directly.** Any change — a tailored version, a correction, a new framing — must be generated as a brand-new output file. Your base variants and their editable sources should be treated as read-only fact bases for this system.

## Tier A (Precision) — dynamic, per job, via resume-tailor skill

1. Give the `resume-tailor` skill the JD plus all your resume variants as the combined fact base (not just one snapshot).
2. Let it recombine facts across variants toward whichever framing the JD calls for, applying its gap-severity framework. **Scope-coherence rule: the recombined bullets for a single experience block must still read as something one person plausibly did in that time frame — don't stack the full depth of every framing onto the same block.** Pick the framing the JD wants and go deep there; keep the others light or omitted.
3. Convert the resulting "Tailored Resume" output into your rendering pipeline's content schema and render a new versioned output.
4. Copy the rendered PDF to your dashboard's tailored-notes folder before the next render overwrites the default output location.
5. Never overwrite your source variants or their base content files.

## Tier B (Volume) — pick the closest existing variant, no new content generated

This is selection, not tailoring. Skim the JD for its dominant flavor and pick the closest variant:

- JD emphasizes model training, fine-tuning, offline eval, classical ML → the MLE-leaning variant.
- JD emphasizes backend services, APIs, infra, deployment/ops → the backend-leaning variant.
- JD emphasizes RAG, retrieval, search, data/indexing pipelines → the retrieval-leaning variant.
- Genuinely ambiguous / balanced JD → pick a sensible default and say so; don't force a match that isn't there.

No per-job confirmation needed for this selection if you've opted into no-confirmation Tier B. Log which variant was used in `application_log.csv` either way.

## Verification before submit

Confirm the uploaded filename shown on the page matches the intended resume variant. If it doesn't match or can't be verified, don't submit — log `Needs user`/`Blocked`.
