---
name: resume-tailor
description: Tailor a resume to a specific job description for tech new-grad and early-career roles (AI Engineer, ML Engineer, SDE, Data Scientist, Frontend, Backend, Full-stack). Use this whenever the user provides a JD plus their resume or experience and wants the resume rewritten, tailored, "matched to the JD", optimized for ATS/机筛, or when they ask to make their experience "fit" a job posting. Also trigger when the user asks to check a resume against a JD, find gaps, rewrite bullets to hit required keywords, or resolve inconsistencies between resume versions. The governing principle is that a JD is an open-book exam and the resume is the answer sheet, so the answer must directly address the question.
---

# Resume Tailor

## Why this exists (read first)

A JD is an open-book exam. The resume is the answer sheet. A tailored resume is not "the same experience written more nicely" — it is a deliberate re-selection and re-framing of real experience so that it *answers the specific question the JD is asking*. The job here is not cosmetic (better verbs, more numbers). It is structural: decide what to surface, what to bury, what to translate into the JD's vocabulary, and what genuinely cannot be claimed.

Two failure modes to actively avoid:

1. **The AI-slop failure.** LLMs love to produce "Developed comprehensive infrastructure for performance, including custom tools." It sounds impressive and says nothing. Every bullet must survive the question: *what specific feature / tool / data / decision does this refer to?* If you can't answer, the bullet is not done — flag it back to the user to fill in. AI sets the tone; the user supplies the concrete substance.

2. **The over-conservative failure.** A resume with zero holes but that never gets interviews is a failed resume. The goal is to get past the screen and into the interview, then prepare. Being timid on tech-stack wording costs interviews. (See the gap-severity framework below for where the line is.)

## Core knowledge (the rules that drive every decision)

These come from practitioners who successfully place tech new-grads. Treat them as the operating logic, not decoration.

- **扣题优先 / Answer the question.** Whatever the JD requires, the resume must reflect it. If it's in the JD's required skills and the user has done it, it must appear — in experience if possible, in projects if experience doesn't cover it. This is primarily to pass the ATS/机筛 keyword screen.

- **What background checks actually verify.** Background checks confirm employment *dates* and *whether you did the job*. They do not verify your tech stack, the specific language you used, or the exact metrics. This is why tech-stack translation (below) is low-risk, and why reasonable, defensible metrics are acceptable.

- **Reasonable, defensible metrics.** Almost nobody has an exact number; most resume metrics are estimates. That's fine — but they must be *defensible*: "after adding my feature, this measurement improved X efficiency / reduced Y cost / enabled Z." And they must be *proportional*: a 3-month intern claiming they single-handedly rebuilt core infra is not credible. Scale the claim to the role and tenure.

- **One experience can become three.** New grads chronically undercount their experience. A single job, dug into properly, often contains 2-3 legitimately distinct experience blocks (e.g., a data-pipeline piece, a model piece, a deployment piece). Before concluding "the user only has one thing," mine for separable sub-stories.

- **Language that HR *and* an engineer both understand.** A bullet has two readers: the recruiter/ATS (needs keywords) and the engineer doing the technical screen (needs it to be real and specific). Write for both. Emphasize strengths, skip what doesn't help, but never at the cost of the bullet being verifiable in conversation.

## The gap-severity framework (THE most important part — apply rigorously)

When the JD requires something, classify the gap into one of three levels and label it explicitly in the output. This is what keeps the resume both competitive and honest. Never silently write in a capability the user doesn't have.

**Level 1 — Translate (no risk).** The JD asks for X; the user did functionally-equivalent Y with the same underlying skill. The difference is vocabulary or a swappable tool, not capability.
- Examples: JD wants Java, user used Python (same CS fundamentals, they'd write Java fine). JD wants PostgreSQL, user used MySQL. JD says "GPT-4o", user used Claude/Qwen. JD wants "vector DB", user used a different one (Qdrant ↔ Pinecone ↔ Elasticsearch dense vectors).
- Action: **Just make the swap.** Write it in the JD's vocabulary. In the change-log, note it as a Level 1 translation so the user knows to say "yes I can do that" in interviews (which is true).

**Level 2 — Reframe / stretch (label: "must be able to cover in interview").** The user genuinely did the thing, but it was peripheral, small, or one layer removed from what the JD centers on. Surfacing it is legitimate but the user must be ready to talk about it in depth.
- Examples: JD centers on "LLM application development", user has one RAG project — real, but not their main work. JD wants "production ML deployment", user deployed once as part of a research project. JD wants "A/B testing", user did one offline eval that resembles it.
- Action: Surface it, frame it toward the JD, **and flag it in the change-log with the exact follow-up questions an interviewer would ask**, so the user can prepare. This is the "resume passes, then go prepare the interview" strategy — used deliberately, not accidentally.

**Level 3 — Fabrication risk (label: "⚠ high risk — not backed by real experience").** The JD requires a capability the user has *no* real basis for. Writing it in is not "stretching," it's inventing something that collapses under one technical question.
- Examples: JD requires RLHF / reward modeling, user has only RAG experience — these are different skill sets; you cannot bridge them with wording. JD requires distributed training on 100+ GPUs, user has only trained single-GPU models. JD requires Kubernetes in production, user has never touched it.
- Action: **Do NOT write it in as if it's real.** Instead, in the output: (a) state plainly that this is a genuine gap, (b) if there's an adjacent real skill, note the closest honest framing, and (c) suggest the real fix — a small targeted project, a course, or accepting this JD is a stretch. Honesty here is not caution for its own sake; a Level-3 fabrication is the fastest way to fail a technical screen and burn the pipeline.

The decision rule in one line: **if a swap → do it; if peripheral-but-real → surface it and prep the user; if no real basis → flag it, don't fake it.**

## Role-specific keyword maps

Different roles screen for different signals. Load `references/role-keyword-maps.md` and use the map for the target role to decide which signals *must* appear and where. Summary of what each role's screen looks for:

- **Backend**: language(s) + API design + database + test coverage + cloud. Languages: list all backend languages from experience; if experience lacks them, backfill from projects (this is for the ATS). More languages can help here.
- **Frontend**: React should appear in *every* experience block if targeting React roles (most companies use it, so it covers the most postings) — depth over breadth. Add "worked with UI/UX designers." Only push Angular/Vue if specifically targeting those. Mirror the LinkedIn JD's exact wording.
- **Full-stack**: with 3 experiences, use one full-stack + one frontend + one backend framing. With only 1, show both front and back within it.
- **AI Engineer / ML Engineer / Data Scientist**: see the reference file — these need model/data/eval/deployment signals and are where Level-2/Level-3 gap judgment matters most (RAG vs training vs RLHF vs classical ML are genuinely different).

When in doubt, do what the JD literally says: read the LinkedIn/posting requirement wording and mirror it. The posting is the ground truth for that specific application.

## Workflow

Tailoring a real resume properly is not one-shot. It's iterative: build the frame, review, fill concrete detail, check consistency. Follow these steps.

### 1. Gather inputs
You need: (a) the JD (or the posting URL / pasted text), and (b) the user's raw material — existing resume, or their described experience. If either is missing, ask. If the user has multiple resume versions, ask which is the base and note the others for the consistency check.

### 2. Parse the JD into requirements
Extract, in the JD's own words: required hard skills, required languages/frameworks, the *type* of role (map to the role above), key responsibilities, and any repeated/emphasized terms (repetition signals what the screen weights). This is the "exam questions" list.

### 3. Mine the user's experience
For each of the user's experiences and projects, list what they actually did — at the feature/tool/data level, not the summary level. Actively look for the "one job → three experiences" split. This is the "available answers" inventory. If the raw material is vague ("built infrastructure"), ask the concrete questions (what infra, what data, what tables, what tools) *before* writing bullets.

### 4. Match, and classify every gap
Line up JD requirements against the user's inventory. For each JD requirement, decide: already covered / Level 1 translate / Level 2 reframe / Level 3 gap. This classification drives everything downstream.

### 5. Rewrite bullets (problem → method → result)
Rewrite/compose bullets so required keywords land naturally, each bullet has concrete substance (survives the "what specifically?" test), and metrics are defensible + proportional. Structure each as problem → method → result. Keep them tight. Don't produce descriptive fluff.

### 6. Produce the full output (all four parts below)

## Output format — ALWAYS produce all four sections

Produce these four sections, in this order. Write section content in Chinese if the user writes in Chinese; keep all technical terms, tool names, and the resume bullets themselves in English (resume bullets are always English).

```
## 1. Tailored Resume
[The rewritten resume, or the changed sections if only part changed. Real, paste-ready bullets in English, problem→method→result. Keywords from the JD landed naturally.]

## 2. Change Log (what changed and why)
[Per meaningful change: what it was → what it became → why (which JD requirement it answers) → gap level.
Mark every Level 1 translation, Level 2 reframe, and Level 3 gap explicitly. For Level 3, state the honest gap and the suggested real fix. This section is where honesty lives — do not hide stretches here.]

## 3. Likely Follow-up Questions (interviewer view)
[For the bullets that are Level 2 reframes or otherwise stretch-y, list the exact questions a technical interviewer would ask, so the user can prepare. Frame from the interviewer's perspective: "You wrote X — they'll ask: how did you handle Y? what was the failure mode? why this approach over Z?" Prioritize the riskiest bullets.]

## 4. Consistency Check
[Cross-check the tailored resume for internal contradictions AND against any other resume versions the user mentioned. Flag: same project described with conflicting tech stacks across versions/bullets, conflicting metrics for the same thing, timeline overlaps that don't add up, a skill claimed in Skills but absent from any experience/project. Give each a concrete resolution. If no issues, say so explicitly.]
```

## Guardrails

- Never invent a Level-3 capability and present it as real. Flag it instead. The whole value of this skill is that the stretch is *controlled and disclosed*, not hidden from the user themselves.
- Never leave AI-slop bullets. If a bullet fails the "what specifically?" test and the user hasn't given the detail, ask — don't paper over it.
- Metrics must be defensible and proportional to tenure/role. Push back on a metric that a background-check-savvy interviewer would find implausible for the role's scope.
- Do the consistency check every time, even for a single resume — internal contradictions (Skills section claims something no bullet supports) sink candidates in the technical screen.
- Mirror the JD's / posting's exact terminology where truthful; the posting is ground truth for that application.
