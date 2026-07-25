# Role Keyword Maps

For each target role: the signals an ATS/机筛 and a technical screener look for, where they must appear, and the gap-judgment traps specific to that role. Load only the map(s) matching the JD's role.

## Table of contents
- Backend
- Frontend
- Full-stack
- AI Engineer (AIE)
- Machine Learning Engineer (MLE)
- Data Scientist (DS)
- Cross-role notes

---

## Backend

Must surface: **language(s) + API + database + test coverage + cloud.**

- Languages: list every backend language the JD names that the user can defensibly claim. If experience blocks don't show a required language, backfill it from a project block — the goal at screen stage is keyword coverage. Here, breadth of languages can help (unlike frontend).
- API: REST / gRPC / GraphQL as the JD specifies; mention design not just usage ("designed/owned endpoints for X").
- Database: name the DB. SQL↔SQL swaps (MySQL↔Postgres) are Level 1. SQL→NoSQL is only Level 1 if the user actually modeled data that way; otherwise Level 2.
- Test coverage: unit/integration tests, coverage %, CI. New grads routinely omit this and it's a cheap, real signal to add if they wrote any tests.
- Cloud: AWS/GCP/Azure + the specific services (Lambda, ECS, S3, etc.) named in the JD.

Trap: don't over-inflate scale ("designed system serving 10M users") for a role/tenure that can't support it — backend interviewers probe scale and it collapses fast.

---

## Frontend

Must surface: **the JD's primary framework, in depth, across every experience block.**

- If targeting React roles (most common): React should appear in *every* experience block, and depth of React > breadth of frameworks. Drop Angular/Vue unless specifically targeting them. Rationale: React covers the most postings, so React-heavy framing maximizes reach.
- If targeting Angular/Vue specifically: same logic, every block about that framework.
- Always add collaboration signal: "worked with UI/UX designers."
- Also surface: state management (Redux/Zustand/etc.), TypeScript, testing (Jest/RTL), responsive/accessibility if the JD mentions them, build tooling if named.
- Mirror the LinkedIn posting's exact wording for the stack.

Trap: listing many frameworks shallowly reads as junior. One framework, deep, reads as hireable.

---

## Full-stack

Must surface: **both ends, distributed sensibly across experience blocks.**

- With 3 experience blocks: frame one as full-stack, one frontend-leaning, one backend-leaning — shows range without diluting any single block.
- With 1 block: show both front and back within it (frontend framework + API/DB/cloud).
- Combine the Backend and Frontend maps above for the specific signals.

---

## AI Engineer (AIE)

Typically = building LLM-powered *applications* / agentic systems, not training foundation models. Must surface signals like: LLM app frameworks (LangChain/LangGraph/LlamaIndex), RAG (retrieval, chunking, embeddings, vector DB), prompt/agent design, evaluation of LLM outputs, inference optimization (KV-cache, quantization, batching, latency/cost), API integration, and productionization.

Gap judgment (critical — AIE/MLE/DS blur but the underlying skills differ):
- Vector DB A ↔ vector DB B, GPT-4o ↔ Claude ↔ Qwen, LangChain ↔ LangGraph: **Level 1**, swap freely.
- "Built one RAG project" when JD centers on "LLM application engineering": **Level 2** — real but surface-and-prep. Interviewer will probe retrieval quality, chunking strategy, eval methodology, failure modes, latency/cost tradeoffs.
- JD requires model *training* / fine-tuning / RLHF / reward modeling and user has only *application/RAG* experience: **Level 3.** Building on top of an LLM is a different skill set from training/aligning one. Do not bridge with wording. Closest honest framing: if the user did any LoRA/adapter fine-tuning or eval-driven iteration, surface that specifically; otherwise flag the gap.

---

## Machine Learning Engineer (MLE)

Typically = end-to-end ML: data → model → training → eval → deployment/serving, often classical ML *and/or* deep learning. Must surface: the ML task type (classification/segmentation/ranking/recsys/etc.), frameworks (PyTorch/TF/sklearn/XGBoost), the training story (data pipeline, features, training loop, hyperparameter work), evaluation (the right metric for the task — AUC/F1/NDCG/Dice/etc.), and deployment/serving (batch vs real-time, latency, monitoring, MLOps tooling).

Gap judgment:
- Framework swaps (PyTorch↔TF), metric naming, one CNN architecture vs another: **Level 1.**
- User did research-grade modeling but JD wants *production* MLE (serving, monitoring, scale): **Level 2** — surface any deployment/eval-at-scale piece and prep for "how did this run in production, how did you monitor drift, how did you handle retraining."
- JD wants a subfield the user has never done (e.g., recsys/ranking when user only did CV segmentation, or distributed multi-GPU training when user only trained single-GPU): **Level 3.** Different data, different infra, different eval. Flag it; suggest a targeted project if the user wants to seriously pursue that JD.

Note the AIE↔MLE distinction on the resume itself: an application/RAG-heavy profile tailored to an MLE-training JD, or a training-heavy profile tailored to an AIE-application JD, usually needs Level-2 reframing plus honest gap-flagging — don't paper over which side of the line the user actually sits on.

---

## Data Scientist (DS)

Typically = analysis, experimentation, statistics, and modeling for decisions. Must surface: SQL (near-universal requirement), statistics / experimentation (A/B testing, causal inference, hypothesis testing), analysis tooling (pandas/numpy, R if named), visualization (Tableau/Looker/matplotlib), business-metric framing (the "so what" — impact on a decision or KPI), and modeling where relevant.

Gap judgment:
- Tool swaps (Tableau↔Looker, R↔Python analysis): **Level 1.**
- User ran offline evals that resemble experiments but never a real A/B test: **Level 2** — surface carefully, prep for "how did you pick the metric, handle sample size/significance, control for confounds."
- JD centers on causal inference / rigorous experimentation and user has only built models (or vice versa): **Level 3** if there's genuinely no basis. DS screens probe statistical reasoning directly; a faked stats claim fails immediately.

---

## Cross-role notes

- A "Skills" section that lists a technology no experience/project bullet supports is a red flag in the technical screen. Every Skills-section claim should be traceable to at least one bullet. This is a core consistency-check item.
- When a JD spans two roles (e.g., "ML Engineer with strong software engineering"), satisfy both maps: the ML signals *and* the SDE signals (clean code, testing, systems).
- The posting's exact wording overrides these generic maps whenever they conflict — mirror the specific JD.
