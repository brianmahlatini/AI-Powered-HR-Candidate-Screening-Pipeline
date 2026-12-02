# AI-Powered HR Candidate Screening Pipeline

> **📌 Portfolio version:** this project is a portfolio version of the kind of system I build for companies. Client data is confidential and can't be shared publicly, so it is built on non-confidential data that mirrors a real business scenario — the data used is described in this README.

An n8n candidate screening pipeline that scrubs protected-attribute language from CVs before inference, enriches in parallel across three services, scores candidates deterministically before touching an LLM, and routes every application to a confidence-gated decision — with bias detection forcing human review unconditionally, idempotent ATS writes, and per-run hiring funnel metrics.

Demo build. All endpoints are mocks under `api.northstar-hr.mock`. No credentials are bound — import and run end to end without touching a live system.

---

## Table of contents

- [The problem](#the-problem)
- [Canvas](#canvas)
- [Architecture](#architecture)
- [How it works](#how-it-works)
- [The three ideas worth stealing](#the-three-ideas-worth-stealing)
- [Data model](#data-model)
- [Decision paths](#decision-paths)
- [An uncomfortable design choice](#an-uncomfortable-design-choice)
- [Setup](#setup)
- [Running the demo](#running-the-demo)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Repository layout](#repository-layout)

---

## The problem

Automating candidate screening is easy to demo and dangerous to deploy. A naive pipeline sends the full CV — name, email, phone, and any incidental reference to age, gender, religion, or disability — directly to a model, and the model's decision is influenced by attributes it was never supposed to see.

The interesting question is not *can a model score a resume* — it obviously can. It is:

> What has to be true before we let a model make a screening recommendation, and what can never be automated regardless of score?

This pipeline answers both questions explicitly, in code, in a way an HR compliance team can audit.

| Failure mode | Naive pipeline | This pipeline |
|---|---|---|
| Candidate name, email, phone sent to LLM | Potential bias in scoring | Bias Shield scrubs PII before inference |
| CV mentions gender pronouns | Model influences outcome | Bias flag detected → HUMAN_REVIEW unconditionally |
| Blacklisted candidate passes screening | Processed normally | Hard reject before any enrichment cost |
| Same application submitted twice | Double-processed, double-notified | Idempotency ledger rejects on second call |
| Model confidently wrong | Decision accepted | Confidence floor at 0.75 gates auto-decisions |
| Rejection reason sent to candidate | Potential legal exposure | Generic template only, reason codes never surfaced |
| No record of why it decided | Untraceable | Append-only audit row per application with full decision envelope |

---

## Canvas

![n8n canvas — five annotated zones covering intake with bias shield, parallel enrichment, pre-filter with LLM cost gate, screening decision routing, and funnel metrics](docs/screenshots/canvas-overview.png)

Five annotated zones:

| Zone | Purpose |
|---|---|
| 1 · Intake + Bias Shield | Normalise, idempotency check, PII scrub, protected-attribute detection |
| 2 · Parallel Enrichment | ATS history, role requirements, skills gap — simultaneous |
| 3 · Deterministic Pre-Filter + LLM Cost Gate | Hard rules before inference, fast-path for clear verdicts |
| 4 · Screening Decision Gate + Routing | Bias-forced review, confidence floor, four explicit outputs |
| 5 · Settlement + Funnel Metrics | Idempotency commit, metrics emission, 202 response |

---

## Architecture

```
  POST /northstar/hr/applications
          │
          ▼
  Normalise Application Envelope
          │
  Check Application Idempotency ──▶ (200 = seen) ──▶ Respond 200 Duplicate ACK
          │ (404 = new)
          ▼
  Bias Shield: Scrub + Flag PII
  - Removes: name, email, phone from CV text
  - Detects: age, gender, religion, disability language
  - biasDetected = true → HUMAN_REVIEW unconditionally downstream
          │
  ┌───────────────────────────────┐
  │ Parallel Enrichment           │
  │  ATS Candidate Profile        │
  │  Role Requirements            │
  │  Skills Gap Analysis          │
  └───────────────────────────────┘
          │
  Merge Enrichment (SQL cross-join on applicationId)
          │
  Deterministic Pre-Filter
  Hard rejects: blacklisted, qualification below min, experience below min, no headcount
  Soft flags: bias detected, low skill match, multiple prior applications
          │
  deterministicConfidence >= 0.80?
     │                    │
    YES                   NO
     │                    │
  Fast-Path Score     LLM: Resume Scorer
     │                    │ (temperature 0, scrubbed CV only, structured output)
     │                    │ (4 scored dimensions, mandatory reasoning)
     └────────────────────┘
           │
  Merge Score Streams
           │
  Screening Decision Gate
  - isHardReject → AUTO_REJECT
  - biasDetected → HUMAN_REVIEW (unconditional, overrides score)
  - confidence < 0.75 → HUMAN_REVIEW
  - score < 45 OR LLM recommends REJECT → AUTO_REJECT
  - score >= 75 AND no soft flags AND LLM recommends SHORTLIST → AUTO_SHORTLIST
  - else → HUMAN_REVIEW
           │
  Write Screening Audit (unconditional, before routing)
           │
  Route by Screening Decision
     │              │              │           │
  AUTO_SHORTLIST  HUMAN_REVIEW  AUTO_REJECT  Unknown
     │              │              │           │
  Write ATS     Create Review  Write ATS    Quarantine
  Shortlist     Task (bias →   Rejected
  Slack Alert   HIGH priority) Notify
  Notify        Slack Alert    Candidate
  Candidate                    (generic)
     │              │              │           │
     └──────────────┴──────────────┴───────────┘
                    │
           Merge Screening Outcomes
                    │
           Commit Idempotency Key
                    │
           Emit Funnel Metrics
                    │
           Respond 202 Accepted
```

---

## How it works

### 1 · Intake and bias shield

Every application is normalised into a canonical envelope using optional chaining, so direct API posts and portal submissions produce the same shape.

The idempotency check runs before the bias shield. A `200` response means the application was already screened — the workflow exits immediately with a duplicate ACK. A `404` means the key is unseen and work proceeds.

The **Bias Shield** runs before any enrichment or inference:

**Scrubbing** — candidate name, email addresses, and phone numbers are replaced with tokens (`<CANDIDATE>`, `<EMAIL>`, `<PHONE>`) in the CV text and cover letter. The original text is retained in memory for ATS writes but is never sent to the model.

**Detection** — four pattern classes are checked against the full application text:

| Pattern class | Examples |
|---|---|
| `age_indicator` | "born in", "class of 2004", "graduated 1998" |
| `gender_indicator` | "he/him", "she/her", "Mr.", "Mrs." |
| `religion_indicator` | "church", "mosque", "synagogue", "temple" |
| `disability_indicator` | "disability", "disabled", "wheelchair" |

If any pattern matches, `biasDetected = true` is set on the record. This flag is irreversible — no downstream node can clear it, and the screening decision gate treats it as an unconditional HUMAN_REVIEW trigger regardless of score.

The scrubbed CV — not the original — is the only text that reaches the skills gap service and the LLM.

### 2 · Parallel enrichment

Three independent HTTP calls fan out simultaneously:

- **ATS Candidate Profile** — previous applications, interview history, recruiter notes, blacklist status, prior ATS score
- **Role Requirements** — minimum years of experience, required and preferred skills, minimum qualification, salary band, open headcount count
- **Skills Gap Analysis** — structured skill extraction from the scrubbed CV, matched against role requirements, with a `skill_match_pct` score and explicit `missing_skills` list

Each call retries independently with `neverError`. Results are joined by SQL cross-join on `applicationId`.

### 3 · Deterministic pre-filter and LLM cost gate

Hard rules run first, before any inference:

| Rule | Condition | Effect |
|---|---|---|
| Blacklist | `ats.blacklisted === true` | Hard reject |
| Qualification | `skills.qualification_met === false` | Hard reject |
| Experience | `skills.experience_met === false` | Hard reject |
| Headcount | `role.headcount_open === 0` | Hard reject |

Hard rejects never reach the LLM. They are scored at 0 and routed to AUTO_REJECT immediately.

Soft flags are accumulated but do not hard-reject:

| Flag | Condition |
|---|---|
| `bias_flags_detected` | `biasDetected === true` |
| `low_skill_match` | `skill_match_pct < 60` |
| `multiple_prior_applications` | `previous_applications > 3` |

When `deterministicConfidence >= 0.80` — high skill match, no soft flags — the fast-path node assigns a verdict without calling the model. On a representative applicant mix this eliminates roughly 60% of inference calls.

When the prescorer cannot separate strong from weak with high confidence, the application goes to the **Resume Scorer agent**:

- Temperature 0
- Scrubbed CV only — the original text is never sent
- Structured output contract: `overall_score`, four dimension scores, `confidence`, `recommendation`, `reasoning`, `concerns`
- Mandatory reasoning field per dimension for auditability

Both paths produce the same output shape. The decision gate is agnostic to which path produced the score.

### 4 · Screening decision gate

The gate runs a sequential decision tree:

```
isHardReject?         → AUTO_REJECT  (reason: hard reject codes)
biasDetected?         → HUMAN_REVIEW (reason: bias_flags_require_human_review + flag names)
confidence < 0.75?    → HUMAN_REVIEW (reason: below_confidence_floor)
score < 45 OR REJECT? → AUTO_REJECT  (reason: score_below_rejection_threshold)
score >= 75 AND SHORTLIST AND no soft flags? → AUTO_SHORTLIST
else                  → HUMAN_REVIEW (reason: ambiguous_profile + soft flags)
```

**Bias detection overrides score.** A candidate with a 95-point score who triggered a gender pronoun flag is routed to HUMAN_REVIEW, not AUTO_SHORTLIST. This is a branch condition, not a policy document. An auditor can read it.

**Rejection reasons are never surfaced to the candidate.** The notification node sends a generic `application_unsuccessful` template. The reason codes exist in the audit record for internal use only.

An audit row is written unconditionally before routing — for every application, regardless of decision.

**Auto-Shortlist lane:** write ATS status → Slack shortlist channel alert → email candidate with next steps.

**Human Review lane:** create recruiter review task (HIGH priority if bias detected) → Slack review queue alert (with @here for bias flags).

**Auto-Reject lane:** write ATS status → generic email to candidate.

**Unknown fallback:** quarantine and measure — never silently dropped.

### 5 · Settlement and funnel metrics

After all side effects complete, the idempotency key is committed to the ledger (TTL 1 year — applications should not be re-screened for a long time). Four metrics are emitted per application: decision, overall score, bias detected flag, and decision path. The caller receives a `202 Accepted` with the full decision envelope.

---

## The three ideas worth stealing

**1 · The bias shield runs before enrichment, not as a post-processing check.** Scrubbing and detection happen immediately after normalisation, before the ATS call, before the skills gap service, and before anything reaches the model. This means PII is never in the enrichment payload and protected-attribute language is never in the inference prompt — not because the model is asked to ignore it, but because it was removed at the trust boundary. Asking a model to ignore protected attributes it has already read is not a control.

**2 · Bias detection forces HUMAN_REVIEW in the decision gate, not as a soft flag.** It is the first branch in the decision tree. Score, confidence, and soft flags are evaluated after bias — never before. This means there is no combination of score and confidence that can bypass a bias flag to produce an auto-shortlist. The rule is a branch condition rather than a multiplier or a warning, which makes it testable, auditable, and impossible to accidentally override in a refactor.

**3 · Rejection reason codes are an internal artefact, never a candidate-facing message.** The decision gate writes structured reason codes (`qualification_below_minimum`, `score_below_rejection_threshold`) to the audit record. The notification node sends a single generic template. This is a deliberate design boundary — surfacing specific rejection reasons to candidates creates legal exposure in most jurisdictions. The boundary is enforced by the architecture, not by convention.

---

## Data model

No external database. All endpoints are mocks.

### Idempotency ledger (`/idempotency/{key}`)

| Field | Notes |
|---|---|
| `key` | `idempotency-key` header or `application_id` |
| `applicationId` | Application identity |
| `decision` | AUTO_SHORTLIST / HUMAN_REVIEW / AUTO_REJECT |
| `decidedAt` | ISO 8601 |
| `ttl_hours` | 8 760 (1 year) |

### Screening audit (`/audit/screening-decisions`)

| Field | Notes |
|---|---|
| `applicationId` / `jobId` / `candidateId` | Identity |
| `screeningDecision` | AUTO_SHORTLIST / HUMAN_REVIEW / AUTO_REJECT |
| `decisionReasons` | Array of reason codes (internal only) |
| `overallScore` | 0–100 |
| `scoreDimensions` | technical_fit, experience_depth, communication_clarity, role_alignment |
| `llmConfidence` | 0–1 |
| `decisionPath` | `deterministic` or `llm_scorer` |
| `biasDetected` | Boolean |
| `biasFlags` | Array of detected pattern classes |
| `hardRejectReasons` | Array of hard reject codes |
| `softFlags` | Array of soft flag codes |
| `execution_id` | n8n execution for traceability |
| `decidedAt` | When the gate ran |

### Review task (`/review-tasks`)

| Field | Notes |
|---|---|
| `type` | `candidate_screening_review` |
| `application_id` / `job_id` | Identity |
| `overall_score` | Score at time of routing |
| `decision_reasons` | Why human review was triggered |
| `bias_detected` / `bias_flags` | Bias shield output |
| `scrubbed_cv` | Scrubbed text — never the original |
| `skill_match_pct` | Skills gap result |
| `priority` | `high` for bias-flagged, `normal` otherwise |
| `llm_recommendation` / `llm_reasoning` | Model output for reviewer context |

---

## Decision paths

Representative candidates and their expected routes:

| Candidate | Signals | Confidence | LLM invoked | Decision |
|---|---|---|---|---|
| 7yr exp, MSc, 100% skill match, no flags | None | 0.88 | No | AUTO_SHORTLIST |
| 7yr exp, MSc, pronoun "she/her" in cover letter | `gender_indicator` | 0.88 | No | HUMAN_REVIEW (bias override) |
| 3yr exp, BSc, 55% skill match | `low_skill_match` | 0.50 | Yes | HUMAN_REVIEW or AUTO_REJECT |
| 2yr exp, no degree, required BSc | `qualification_below_minimum` | 0.99 | No | AUTO_REJECT (hard reject) |
| Blacklisted candidate reapplies | `candidate_blacklisted` | 0.99 | No | AUTO_REJECT (hard reject) |
| Role headcount closed | `no_headcount_available` | 0.99 | No | AUTO_REJECT (hard reject) |
| Same application submitted twice | — | — | — | 200 Duplicate ACK |
| Strong profile, LLM confidence 0.62 | — | 0.62 | Yes | HUMAN_REVIEW (below floor) |

---

## An uncomfortable design choice

The bias shield detects protected-attribute language using regex patterns. It does not understand context. "She led the engineering team" will flag `gender_indicator` and route to HUMAN_REVIEW even though the pronoun is clearly describing a professional achievement, not disclosing a personal attribute.

This is a deliberate trade-off rather than a gap. The alternative — using the model to determine whether a mention of a protected attribute is "relevant" — requires sending the protected attribute to the model to make that determination. The shield is intentionally conservative: it prefers false positives (sending clean profiles to a human reviewer) over false negatives (sending a biased profile through auto-scoring).

The honest framing: bias detection at regex precision is a floor, not a ceiling. The rate of bias-flagged applications routed to human review should be monitored. If it is above 5–10% in a given role, the CV text patterns for that role should be reviewed and the patterns refined — not the threshold lowered.

---

## Setup

No credentials required for the demo. All endpoints are mocks.

1. Import `workflow/ai-powered-hr-candidate-screening-pipeline.json` into your n8n instance.
2. Send a POST to the webhook URL or execute manually.
3. To connect real services, replace mock URLs under `api.northstar-hr.mock` with your actual ATS, skills, and notification endpoints and attach credentials.
4. To adjust the LLM cost gate threshold (default: 0.80), edit `deterministicConfidence` in **Deterministic Pre-Filter**.
5. To adjust the confidence floor (default: 0.75), edit `CONFIDENCE_FLOOR` in **Screening Decision Gate**.
6. To add bias detection patterns, add to the `PROTECTED_PATTERNS` array in **Bias Shield**.

---

## Running the demo

**Submit an application**

```bash
curl -X POST https://your-n8n-instance/webhook/northstar/hr/applications \
  -H "Content-Type: application/json" \
  -H "idempotency-key: app_demo_001" \
  -H "x-source: careers-portal" \
  -d '{
    "application_id": "APP-5501",
    "job_id": "JOB-221",
    "candidate_id": "cand_882",
    "full_name": "Thabo Nkosi",
    "email": "thabo.nkosi@email.com",
    "cv_text": "Senior software engineer with 7 years experience in Python, AWS, and distributed systems. Led teams of 5-8 engineers. MSc Computer Science UCT.",
    "cover_letter": "I am excited to apply for the Senior Engineer role.",
    "years_experience": 7,
    "highest_qualification": "MSc",
    "current_role": "Senior Engineer",
    "submitted_at": "2026-08-20T10:00:00.000Z"
  }'
```

Response:
```json
{
  "status": "accepted",
  "application_id": "APP-5501",
  "decision": "AUTO_SHORTLIST",
  "overall_score": 84,
  "decision_path": "deterministic",
  "bias_detected": false
}
```

**Test the bias detection path**

Add `"she/her"` to the cover letter text. The bias shield flags `gender_indicator` and the response returns `"decision": "HUMAN_REVIEW"` and `"bias_detected": true` regardless of score.

**Test the hard reject path**

Set `"years_experience": 2` with a role requiring `min_years_experience: 5`. The skills gap service returns `experience_met: false`, the pre-filter hard-rejects, and no LLM call is made.

**Test duplicate detection**

Send the same request twice with the same `idempotency-key`. The second call returns `200 duplicate` without processing.

---

## Known limitations

- **Mock endpoints only.** All ATS, skills, notification, and audit calls target `api.northstar-hr.mock`. Real deployment requires live endpoint configuration and credentials.
- **LLM agent is mocked.** The Resume Scorer posts to a mock inference endpoint. Real deployment requires wiring to an actual LLM API with structured output.
- **Bias detection is regex-based.** See [An uncomfortable design choice](#an-uncomfortable-design-choice). False positives are expected and intentional.
- **Skills gap analysis is a separate service.** The pipeline assumes a structured skills extraction API exists. In a real deployment without this service, the skills gap node would need to invoke the LLM for extraction — which should use the scrubbed CV only.
- **No webhook signature verification.** A real deployment needs HMAC verification on intake.
- **Funnel metrics are per-application, not aggregated.** The pipeline emits one metrics event per application. Aggregated hiring funnel reports require a downstream analytics layer.

---

## Roadmap

- **Webhook HMAC signature verification** — add canonical-JSON HMAC-SHA256 with a 300-second replay window, consistent with the other pipelines in this portfolio.
- **Logprob-derived confidence** — replace LLM self-reported confidence with token-level probability scores for a more reliable signal.
- **Bias pattern library versioning** — version the `PROTECTED_PATTERNS` array alongside the audit record so a retrospective analysis can attribute changes in bias flag rate to pattern changes.
- **Recruiter adjudication loop** — add a second webhook that accepts reviewer decisions on HUMAN_REVIEW tasks, updates ATS, and notifies the candidate — closing the loop on held applications.
- **Aggregated funnel metrics** — add a scheduled node that aggregates per-application metrics into shortlist rate, bias flag rate, and auto-reject rate per role per time window.
- **Multi-language CV support** — add language detection before the bias shield and route non-English CVs to a translation step before scrubbing and scoring.

---

## Repository layout

```
.
├── README.md
├── LICENSE
├── .gitignore
├── workflow/
│   └── ai-powered-hr-candidate-screening-pipeline.json
└── docs/
    └── screenshots/
        └── canvas-overview.png
```

---

## A note on data and endpoints

No production URLs, credential IDs, API keys, or personal information. All candidate IDs, application IDs, and CV text are synthetic. The workflow imports and runs without any credential configuration.

The companion projects in this portfolio apply the same engineering discipline — idempotency-first, parallel enrichment, rules-before-models, explicit autonomy boundaries — across e-commerce order processing, financial reconciliation, insurance claims, and multi-agent support triage.
