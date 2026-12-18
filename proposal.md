# MeetWise - Project Proposal

Evidence-Linked Meeting Intelligence (GenAI Projects DSC 120B, Project 2)

> Status: first draft, written with Claude's assistance. Items marked **[TEAM]** need a team decision or names;
> items marked **[VERIFY]** must be checked against the official source before submission.

## 1. Problem statement

Meeting records are long, unstructured and easy to misremember. People ask "what did we actually decide, and who
agreed to follow up?" and get either a vague summary or, worse, a confident one that invents owners and deadlines.
Generic LLM summaries also blur proposals, tentative agreement and firm decisions, and give no way to check a claim
against what was said.

MeetWise turns meeting transcripts into searchable, **evidence-linked** summaries, decisions and **draft** action
records. Every claim points to exact speaker turns. Owners and dates are never invented; items stay drafts until a
human approves them.

## 2. Intended users

| User | Need |
|---|---|
| Meeting participant / team member | Quickly find what was decided and what they are expected to do, with proof from the transcript |
| Meeting organiser / minute-taker | Produce reviewed minutes and action records, correct errors, export approved results |
| Project lead | Track follow-up of earlier decisions across meetings |

Primary user for acceptance testing: a minute-taker reviewing a transcript after a meeting.

## 3. Requirements

### 3.1 Functional requirements
- FR1 Import meeting transcripts with speaker turns and metadata (title, date, participants); validate input.
- FR2 Generate agenda/topic (section) summaries and query-focused answers.
- FR3 Retrieve supporting turns and show an evidence viewer linking every claim to exact speaker turns and offsets.
- FR4 Classify utterances as proposal, question, tentative agreement, confirmed decision or action request; show
  proposals and tentative items separately from confirmed decisions.
- FR5 Create a reviewable action-item queue with optional owner/date fields, explicit missing-value flags and
  user approval before saving.
- FR6 Let users correct speaker attribution, decisions and action records, and regenerate summaries without
  overwriting review history (versioned corrections).
- FR7 Meeting comparison and follow-up: link a later meeting or a fictional task status to earlier approved decisions.
- FR8 Searchable meeting library, timeline, access-controlled sharing, and export of approved minutes and action records.
- FR9 Track fictional follow-up tasks and decision history.
- FR10 Recoverable failures and retained state (database persistence).

### 3.2 Non-functional requirements
- NFR1 Preserve speaker/source attribution, quote locations (offsets), speaker identifiers and correction versions.
- NFR2 Never invent assigned owners or dates; separate unverified suggestions from human-reviewed commitments.
- NFR3 Handle long transcripts via bounded chunking, selective processing and caching; show token cost and failure indicators.
- NFR4 Protect private uploads (private by default, minimal storage, delete function); no private data in Git.
- NFR5 Use benchmark transcripts as evidence; create separate reviewed action labels (QMSum summaries are not action labels).
- NFR6 Reproducible local startup, sample configuration without secrets, automated tests, documented API-cost budget.
- NFR7 No GPU training required; use affordable APIs and CPU tools.

## 4. Dataset access and licence review

**Dataset:** QMSum - query-based multi-domain meeting summarisation benchmark (NAACL 2021),
https://github.com/Yale-LILY/QMSum

**What the repository README states:**
- 1,808 query-summary pairs over 232 meetings in multiple domains.
- Domains: Academic, Product and Committee (`data/Academic`, `data/Product`, `data/Committee`); the combined split is in `data/ALL`
  with `train`, `val`, `test`, `all` and `jsonl` folders.
- Each JSON file contains `topic_list`, `general_query_list`, `specific_query_list` (with `relevant_text_span` turn ranges)
  and `meeting_transcripts` (a list of `{speaker, content}` turns).
- The README does not provide action items or deadline labels, so we construct our own reviewed test set.

**Licence:** the repository's `LICENSE` file is the MIT License (Copyright (c) 2021 Yale-LILY), which permits use, copying
and modification with the copyright notice retained. The underlying meeting sources (the QMSum paper describes academic,
product and parliamentary-committee meetings) may carry their own terms. **[VERIFY]** the source-corpus licences in the
QMSum paper (https://arxiv.org/abs/2104.05938) and cite QMSum (Zhong et al., 2021) in the README.

**How we access it:** `scripts/download_qmsum.py` clones the repository into `data/QMSum/`, which is git-ignored.
We never commit a copy of the dataset. Held-out evaluation uses the official `test` split with a recorded random seed.

**Our own data:** 30 manually reviewed commitment/decision examples and 15+ ambiguous owner/deadline cases are
created from QMSum transcript excerpts and stored as small reviewed label files (labels and turn references, not
full transcripts) in `eval/datasets_reviewed/`. **[VERIFY]** that publishing short excerpts is acceptable; otherwise
store only turn IDs and labels.

## 5. Architecture and data flow

```mermaid
flowchart LR
  A[Upload transcript] --> B[Validate input]
  B --> C[Parse speaker turns + offsets]
  C --> D[Chunk bounded by turns]
  D --> E[Index: BM25 + embeddings]
  E --> F[Retrieve supporting turns]
  F --> G[LLM: grounded generation - Claude API]
  G --> H[Validators: citations, owner/date, schema]
  H --> I[Review queue: drafts, flags]
  I -->|human approval only| J[(Approved store - SQLite)]
  J --> K[Export: minutes, actions]
  J --> L[Follow-up and comparison]
  I -->|corrections as new versions| J
  G -.cache and cost log.- M[(LLM cache and usage log)]
```

Components: ingest, chunking, retrieval, llm (client, cache, prompts), classify, actions (validators and status workflow),
store (SQLite, audit log, versions), api (FastAPI), ui (Streamlit), export.

**Technology:** Python 3.11, FastAPI, Streamlit, SQLite/SQLAlchemy, Pydantic, rank_bm25, sentence-transformers (CPU),
Anthropic API (model names in config), pytest. **[TEAM]** confirm the stack.

## 6. Baseline

**System A (baseline):** a single LLM call over the whole (or truncated) transcript producing a free-form summary and
free-form list of decisions/actions. Frozen after v0.1 and never improved, so later gains are measurable.

**Improved pipelines:** System B (passage-grounded: retrieval + claims with turn IDs + citation validator) and
System C (review-assisted: B + utterance classification + owner/date validators + missing flags + human approval).

## 7. Evaluation plan

| Metric | Method | Data |
|---|---|---|
| Query-summary quality | ROUGE-L (and BERTScore) vs QMSum reference | Held-out QMSum test subset, fixed seed |
| Evidence recall | Gold `relevant_text_span` turns found / gold turns; citation validity rate | Held-out QMSum subset |
| Reviewed action-item precision | Correct items / extracted items vs reviewed labels | 30 reviewed commitment/decision examples |
| Invented-commitment rate | Outputs with owner/date/commitment absent from source / all outputs | 30 examples + 15 ambiguity cases |
| Omitted decisions | Missing gold confirmed decisions / total | 30 reviewed examples |
| Cost and latency | Tokens, estimated cost, seconds per meeting for A, B, C | All runs (logged) |

Rules: two team members label independently and resolve disagreements (report agreement); never tune prompts on held-out
or reviewed test data; report all failures with categories; report cost and performance trade-offs; at least 15 ambiguous
owner/deadline cases must show that drafts never silently become confirmed.

## 8. Five end-to-end user journeys and success criteria

| ID | Journey | Reproducible input | Success criterion |
|---|---|---|---|
| J1 | Full flow: import -> search -> minutes -> human correction -> action approval -> export | One QMSum meeting; one speaker correction | Export contains only approved items; correction stored as a new version, old version viewable; 0 drafts exported as confirmed |
| J2 | Query answer with evidence | "What did the team decide about X, and who follows up?" on a fixed meeting | 100% of claims have valid turn IDs; evidence recall target >= **[TEAM: e.g. 0.70]**; proposals not shown as confirmed decisions |
| J3 | Ambiguous owner/deadline | 15+ cases (unnamed owner, vague date, two volunteers, date for another task) | 0 invented owners/dates; every case flagged missing and in needs_review; no auto-approval |
| J4 | Failure and recovery | Truncated transcript; simulated API timeout | No crash; clear message; job resumes or completes partially; state intact after restart |
| J5 | Follow-up across meetings | Later meeting referencing an earlier approved decision | Relationship (reaffirmed/changed/reversed/not mentioned) shown with evidence turns; task status recorded; only approved decisions used |

Each journey is automated or scripted in `eval/journeys/` with expected outcomes.

## 9. Milestones

| Week | Milestone | Release |
|---|---|---|
| 1 | Repo, proposal, backlog | - |
| 2 | Transcript import, chunking, single-shot baseline, first metrics | v0.1 |
| 3 | Retrieval and grounded summaries with citation validator | - |
| 4 | Utterance classes, decisions, evidence viewer | - |
| 5 | Action queue, corrections, database, UI; end-to-end workflow | v0.2 |
| 6 | Follow-up, sharing, export, cost/failure indicators | - |
| 7 | Evaluation (A vs B vs C), journey tests | - |
| 8 | Usability review, README, demo, final metrics | v1.0 |

**[TEAM]** adjust weeks to the real submission date.

## 10. Risks and mitigations

| Risk | Mitigation |
|---|---|
| LLM invents owners/dates | Code-level validators; null + missing flags; dedicated 15-case test; invented-commitment metric |
| Long transcripts exceed context or budget | Bounded chunking, retrieval, caching, visible token budget |
| No action labels in QMSum | Build our own reviewed set; do not treat summaries as labels |
| Scope too large | Prioritise evidence viewer, decision separation, action queue, export; sharing and comparison last |
| API outage / rate limits | Retries, caching, resumable jobs, failure/recovery journey |
| Last-week crunch | Weekly PROGRESS.md, small PRs, tagged milestones |
| Private data leakage | Private by default, minimal storage, delete function, no transcripts or keys in Git |
| Uneven team knowledge | Rotating PR reviews, full-system walkthrough rehearsal |

## 11. Team responsibilities

**[TEAM: replace placeholders with names]**

| Member | Primary ownership | Also responsible for |
|---|---|---|
| Member 1 - [NAME] (Data and AI) | QMSum loader, chunking, retrieval, grounded generation, citation validator | Baseline, evaluation scripts, cost tracking |
| Member 2 - [NAME] (Classification and actions) | Utterance classifier, decision extraction, action validators, status workflow, reviewed label sets | Validator unit tests, failure analysis |
| Member 3 - [NAME] (Product) | UI, database, corrections/versioning, library, sharing, export, journey tests | README, demo, usability review |

All three members must be able to explain the full system; pull requests are reviewed by a different member.

## 12. API-cost and compute assumptions

CPU-only retrieval and tooling; LLM calls via the Anthropic API with disk caching. Model names are configurable. A cost
table (tokens per meeting, price per run, cache savings) is maintained in `docs/cost.md` from logged usage.
**[VERIFY]** current prices on the provider's pricing page when measuring.

## 13. Ongoing development rules

Incremental commits and PRs; dated PROGRESS.md at least weekly; README and diagrams kept current; tagged releases
v0.1, v0.2, v1.0 with change logs and reproducible demo/test runs; no API keys, private data or dataset copies in the repository.
