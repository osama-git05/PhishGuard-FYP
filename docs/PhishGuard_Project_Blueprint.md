# PhishGuard Project Blueprint

**Project:** PhishGuard: A Hybrid Rule-Based and Local AI System for Email Phishing Detection  
**Document version:** 1.0  
**Updated:** 8 November 2026  
**Purpose:** Main working specification for design, development, testing and evaluation.

This document combines the submitted proposal, revised logbook and proposed implementation decisions. It is a living specification, not evidence that every described feature exists. Update it when an implementation decision changes and link completed work to code, tests or evaluation records.

**Status labels:** Confirmed = agreed project direction; Reported = described in the supplied records but not independently verified against code; Proposed = recommended implementation; Open = requires a decision or experiment; Optional = outside the core delivery.

## Contents

1. [Project overview and aim](#1-project-overview-and-aim)
2. [Target users and scope](#2-target-users-and-scope)
3. [Objectives and requirements](#3-objectives-and-requirements)
4. [Technologies and hardware](#4-technologies-and-hardware)
5. [System architecture](#5-system-architecture)
6. [User workflow](#6-user-workflow)
7. [Email retrieval and processing](#7-email-retrieval-and-processing)
8. [Rule-based detection](#8-rule-based-detection)
9. [Local AI analysis](#9-local-ai-analysis)
10. [Hybrid detection and risk scoring](#10-hybrid-detection-and-risk-scoring)
11. [Interface and user experience](#11-interface-and-user-experience)
12. [Database and data management](#12-database-and-data-management)
13. [Security and privacy](#13-security-and-privacy)
14. [Performance measurement and evaluation](#14-performance-measurement-and-evaluation)
15. [Datasets and experimental design](#15-datasets-and-experimental-design)
16. [Testing and acceptance criteria](#16-testing-and-acceptance-criteria)
17. [Development roadmap and progress](#17-development-roadmap-and-progress)
18. [Installation and deployment](#18-installation-and-deployment)
19. [Risks, limitations and open decisions](#19-risks-limitations-and-open-decisions)
20. [Optional features and future work](#20-optional-features-and-future-work)
21. [Diagrams and documentation](#21-diagrams-and-documentation)
22. [References and decision log](#22-references-and-decision-log)
23. [Research questions and contribution](#23-research-questions-and-contribution)
24. [API contracts and processing states](#24-api-contracts-and-processing-states)
25. [Failure handling and recovery](#25-failure-handling-and-recovery)
26. [Configuration and reproducibility](#26-configuration-and-reproducibility)
27. [Repository structure and engineering workflow](#27-repository-structure-and-engineering-workflow)
28. [Ethics and participant feedback](#28-ethics-and-participant-feedback)
29. [Definition of done and demonstration](#29-definition-of-done-and-demonstration)
30. [Immediate next actions](#30-immediate-next-actions)
31. [Glossary](#31-glossary)

## 1. Project overview and aim

**Confirmed.** PhishGuard is a locally deployed application that helps non-technical Gmail users assess suspicious English-language emails. It combines deterministic technical checks with a locally hosted language model, then presents a risk level, supporting evidence, a plain-language explanation and recommended verification steps.

**Aim:** Develop and evaluate a hybrid phishing detection prototype that provides evidence-based, understandable assessments while prioritising data privacy.

Rules screen each retrieved message. Messages meeting an escalation policy receive additional local AI analysis. Users can also request a deeper assessment manually. Evaluation compares rule-only, LLM-only and hybrid processing, including phishing emails missed by the initial rules.

Local inference means email content is not sent to an external AI provider. Gmail access still communicates with Google. Initial dependency and model downloads require internet access. The application is an assessment aid; a Low result does not establish that a message is safe.

## 2. Target users and scope

**Primary user:** An individual Gmail user who needs clear explanations without interpreting raw email headers. The MVP is a single-user local application. An administrator dashboard is not a core requirement.

| Category | Included in core scope | Excluded or deferred |
|---|---|---|
| Email service | Gmail through read-only OAuth | Outlook and other providers |
| Language | English | Multilingual evaluation |
| Threat scenarios | Credential requests, invoice/payment scams, impersonation, urgency and account threats | Comprehensive targeted-attack detection |
| Analysis | Headers, sender identities, static URL inspection and message language | Attachment malware analysis and opening destination links |
| Response | Explain risk and suggest independent verification | Automatically block, delete, reply to or quarantine emails |
| Deployment | Windows local application accessed through a browser | Browser extension, shared cloud service and mobile app |

**Proposed MVP:** Manual email selection, automatic rule screening of the selected messages, conditional LLM analysis, manual deep assessment, evidence display and local history. Periodic mailbox monitoring is a separately prioritised enhancement.

## 3. Objectives and requirements

### 3.1 Proposal objectives

The submitted proposal contains **11 main objectives and two optional objectives**. Preserve these identifiers when mapping implementation evidence to the final report.

| ID | Objective summary | Expected evidence |
|---|---|---|
| O1 | Research phishing, existing systems and local AI | Critical literature review |
| O2 | Define users, requirements, scope and suitable data | Requirements and dataset register |
| O3 | Design architecture and deployment | Diagrams and design decisions |
| O4 | Implement secure Gmail access and email selection | OAuth integration and tests |
| O5 | Implement technical phishing checks | Rules, fixtures and findings |
| O6 | Integrate local AI with structured explanations | Model adapter and comparison records |
| O7 | Combine findings and build the interface | Hybrid engine and working UI |
| O8 | Compare detection methods and resource usage | Repeatable evaluation and results |
| O9 | Conduct functional, integration and security testing | Test cases and defect records |
| O10 | Refine reliability and usability | Documented fixes and feedback |
| O11 | Document, package and demonstrate the system | Guides, report, logbook and demo |

### 3.2 Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR01 | Connect and disconnect Gmail without collecting the user's password | Must |
| FR02 | List a bounded set of messages and let the user select messages for assessment | Must |
| FR03 | Normalise supported email bodies, headers and URLs | Must |
| FR04 | Run deterministic checks and record evidence and unavailable checks | Must |
| FR05 | Route eligible messages to local AI and allow manual deep assessment | Must |
| FR06 | Produce Low/Medium/High risk with separate completion and coverage states | Must |
| FR07 | Display evidence, plain-language explanation and recommended actions | Must |
| FR08 | Store and delete local assessment history | Must |
| FR09 | Run repeatable rule-only, LLM-only and hybrid evaluations | Must |
| FR10 | Explain retrieval, parsing and inference failures accurately | Must |
| FR11 | Periodically retrieve and screen new messages with an explicit user toggle | Could |

### 3.3 Non-functional requirements

- **Privacy:** AI requests remain on the local machine; tokens never appear in UI responses, ordinary logs or Git history.
- **Security:** Untrusted email text cannot invoke tools, scripts or arbitrary network requests.
- **Usability:** Risk is communicated with text and icons as well as colour. Explain technical checks in everyday language.
- **Reliability:** An unavailable model or failed assessment is never silently presented as a completed Low-risk assessment.
- **Performance:** Record end-to-end latency and peak resource use on the declared hardware; set numeric acceptance targets after pilot measurements.
- **Maintainability:** Separate retrieval, parsing, rules, model access, scoring and presentation. Version rules and prompts.
- **Reproducibility:** Preserve dataset splits, configuration, model identity and evaluation scripts.

## 4. Technologies and hardware

| Component | Technology | Status and purpose |
|---|---|---|
| Interface | React + TypeScript | Confirmed; email list, results and evidence highlights |
| Backend | Python + FastAPI | Confirmed; retrieval, orchestration and analysis endpoints |
| Persistence | SQLite | Confirmed; local history and evaluation metadata |
| Email access | Gmail API + OAuth 2.0 | Confirmed; authorised read-only access |
| Google client | Google Python API and OAuth libraries | Planned; exact versions to be pinned |
| Local inference | Ollama | Confirmed direction; local model execution |
| Model candidates | Qwen3 4B and Gemma4 Scam | Reported preliminary tests; final identity and selection require verification |
| Output validation | Pydantic / JSON Schema | Proposed; validate backend and model contracts |
| Testing | pytest; frontend tools selected during setup | Proposed; focused component and integration tests |
| Metrics | Python timing, process metrics and NVIDIA telemetry | Proposed; latency, RAM and GPU measurements |
| Version control | Git + GitHub | Confirmed direction; implementation and documentation |

**Recorded development hardware:** Windows 11, 11th-generation Intel Core i7, 32 GB RAM, NVIDIA RTX 3050 Ti with 4 GB VRAM. Confirm the exact CPU, GPU driver and available disk space before benchmarking. Minimum supported hardware remains Open until tested.

**Reported model trials:** Qwen3 4B ran through Ollama; Gemma4 Scam appeared more responsive after configuration changes. These observations establish feasibility only. Do not infer accuracy, full GPU placement or final model superiority from VRAM usage or a few examples. Record the exact model tag, digest, licence, quantisation and context limit before selection.

## 5. System architecture

**Proposed component boundaries:**

| Component | Responsibility | Must not do |
|---|---|---|
| React UI | Selection, progress, evidence and history | Receive OAuth refresh tokens or run email scripts |
| Gmail adapter | OAuth and bounded read-only retrieval | Make classification decisions |
| Email parser | Normalise bodies, headers, addresses and links | Fetch arbitrary email URLs |
| Rule engine | Produce reproducible technical findings | Invent missing authentication results |
| Analysis orchestrator | Manage jobs, escalation and failures | Treat model output as executable instructions |
| Ollama adapter | Submit bounded input and validate structured output | Contact external AI endpoints |
| Risk engine | Apply versioned aggregation policy | Convert missing information into reassurance |
| Repository layer | Persist selected records and versions | Store tokens in analysis tables |

```mermaid
flowchart TD
    UI["Local React interface"] --> API["FastAPI orchestrator"]
    API --> G["Gmail adapter"]
    G --> Google["Google Gmail API"]
    API --> P["Email parser"]
    P --> R["Rule engine"]
    R --> Gate{"Escalate or manual deep assessment?"}
    Gate -->|Yes| L["Local Ollama model"]
    Gate -->|No| H["Risk and evidence aggregation"]
    L --> V["Output and evidence validation"]
    V --> H
    H --> DB["Local SQLite history"]
    H --> UI
```

The Google connection is external. Backend processing, storage and inference are local. Bind services to loopback by default, restrict allowed origins and validate requests to local endpoints. Avoid shared-machine or LAN exposure in the MVP.

## 6. User workflow

1. Start PhishGuard and see backend/model readiness.
2. Connect Gmail through Google's consent flow; the application requests read-only access.
3. Retrieve a limited page of messages. Select one or more to assess.
4. The backend retrieves the required content, normalises it and records coverage limitations.
5. Rules analyse every selected message. The escalation policy decides whether local AI is needed.
6. The user sees progress and can request a deep assessment even when automatic escalation was skipped.
7. Results show risk, concrete evidence, a short explanation, recommended verification steps and any limitations.
8. The user can revisit or delete local history and disconnect Gmail.

**Example:** An email claims to come from a bank and asks for immediate password verification. The displayed link points to an unrelated domain. Rules identify the URL discrepancy; AI may identify the coercive account-threat language. The UI explains both findings and recommends opening the bank's known app or independently entered website.

Disconnect stops future access and removes local credentials according to the implemented token policy. Deleting assessment history does not delete messages from Gmail.

## 7. Email retrieval and processing

### 7.1 Gmail access

Use `https://www.googleapis.com/auth/gmail.readonly` for the proposed mailbox-reading workflow. This is a restricted scope; public distribution requirements must be checked for the actual deployment. A local academic test setup must not be described as universally approved public access. See reference R3.

Use a dedicated test account containing synthetic messages during development. Keep credentials outside the repository. Plan consent cancellation, revoked access, token expiry, pagination, rate limits and transient network failures.

### 7.2 Normalised email record

Retain a stable message reference, subject, sender, Reply-To, Return-Path where available, relevant authentication headers, plain text, extracted link destinations and parsing warnings. Keep original and normalised representations separate so evidence can be traced to its source.

- Decode supported MIME structures and character sets; bound input size and nesting.
- Prefer plain text for analysis; extract text from HTML without executing it.
- Preserve displayed anchor text and actual destination separately.
- Identify quoted replies and signatures where practical; record any removal policy.
- Mark missing, malformed or unsupported content explicitly.
- Record input truncation and token budget; do not silently analyse only a prefix.

### 7.3 Authentication evidence

SPF, DKIM and DMARC are not interchangeable API lookups. Prefer authentication results inserted by the trusted receiving system, with a documented trust boundary. Attacker-supplied copies of `Authentication-Results` must not be trusted merely because they exist.

An offline dataset may omit transport context needed for reliable authentication assessment. Missing evidence is **unknown**, not fail or pass. Original SPF conditions generally cannot be reconstructed from arbitrary stored message text. A valid authentication result also does not prove benign intent: an attacker can authenticate mail from a domain they control.

## 8. Rule-based detection

Each rule returns an ID, version, outcome, severity contribution, evidence reference and explanation. Distinguish `triggered`, `not_triggered`, `unknown` and `error`.

| Rule family | Proposed checks | Interpretation limits |
|---|---|---|
| Authentication | Trusted SPF/DKIM/DMARC results and alignment evidence | Missing or untrusted headers remain unknown |
| Sender identity | From, Reply-To and Return-Path relationships | Legitimate mail services can use different domains |
| Display-name impersonation | Claimed organisation versus actual sender identity | Names alone are weak evidence |
| URLs | Display/destination mismatch, IP hosts, unusual encoding, punycode, shorteners | Suspicious structure does not establish maliciousness |
| Domain similarity | Lookalike domains and brand/domain inconsistencies | Requires defensible brand data and false-positive checks |
| Language | Credential requests, payment changes, urgency and threats | Keyword-only warnings are weak and context dependent |

Use URL parsing and registrable-domain logic rather than substring matching. Pin any public-suffix data used. A popular domain is not an unconditional allowlist. Bound URL extraction and regex work to avoid pathological inputs. No automatic destination fetch or reputation API is part of the default design.

Add benign counterexamples for each rule, such as legitimate newsletters, delivery services and routine security notifications. Group correlated signals so the same fact is not counted repeatedly.

## 9. Local AI analysis

**Role:** Analyse social-engineering patterns and explain validated evidence. The model must not assert DNS results, live website behaviour or attachment findings that it has not been given.

### 9.1 Input and output contract

Provide a stable instruction template, delimited untrusted email content, available technical findings and an explicit output schema. Ollama supports schema-based structured outputs; backend validation remains necessary because valid JSON does not establish factual correctness. See R4.

Proposed fields:

| Field | Purpose |
|---|---|
| `suggested_risk` | Model assessment using the allowed risk labels |
| `indicators` | Category, short claim and evidence reference for each finding |
| `explanation` | Brief everyday-language explanation |
| `recommended_actions` | Practical verification steps, without following email instructions |
| `limitations` | Missing information or incomplete input |

Validate schema, permitted values, length limits and evidence references. Check that quoted spans actually occur in the supplied content. Unsupported claims must be removed, rejected or labelled unverified; schema validation alone is insufficient.

### 9.2 Model comparison

Compare candidates on a fixed development set using detection quality, evidence support, output validity, latency and resources. Keep prompt purpose and input policy comparable, document unavoidable model-specific settings and select before final testing.

Record context length, output cap, temperature, quantisation, digest and GPU settings. Use bounded generation and timeouts. Separate model loading time from warm inference. Keep AI text advisory; it cannot silently erase independently verified technical findings.

## 10. Hybrid detection and risk scoring

**Confirmed direction:** Rules first, conditional LLM analysis, evidence-based Low/Medium/High output.

**Proposed policy:**

1. Aggregate technical findings with a versioned rule policy.
2. Escalate when configured indicators or uncertainty conditions apply, or when the user requests deeper analysis.
3. Validate AI findings and combine supported evidence.
4. Preserve serious verified technical findings when the model disagrees.
5. Return the decision together with processing status and coverage limitations.

Exact rule weights, escalation conditions, AI contribution and Low/Medium/High thresholds are **Open**. Tune them on development data, then freeze them. Avoid arbitrary scoring constants presented as validated design.

An internal score is not a calibrated probability. Do not label a score of 80 as an 80% phishing probability without calibration evidence.

| Output dimension | Example values | Purpose |
|---|---|---|
| Risk | Low / Medium / High; nullable if assessment failed | Strength of observed warning evidence |
| Completion | Complete / Partial / Failed | Whether the intended analysis finished |
| AI state | Skipped / Completed / Unavailable / Rejected | What happened to model analysis |
| Coverage | Missing headers, truncation, unsupported language | What the assessment could examine |

A completed rule-only path is valid when policy intentionally skips AI. A failed required AI stage yields a partial assessment, not an equivalent completed hybrid result. Evaluate automatically routed hybrid and manually forced deep assessment separately.

## 11. Interface and user experience

**Proposed screens:** Setup/readiness; Gmail connection and message selection; assessment detail; history; settings/privacy.

The assessment detail should prioritise risk wording, the strongest evidence and recommended next steps. Provide expandable technical details rather than showing raw headers first. Associate each highlight with a finding and a stable evidence reference.

- Use keyboard-accessible controls, visible focus and readable contrast.
- Pair colour with labels and icons.
- Explain unknown information without implying an authentication failure.
- Display email content inertly; block scripts, remote images and automatic navigation.
- Display suspicious destinations as text or defanged links; copying must not navigate.
- Use cautious wording such as “No strong warning signs found in the available information.”
- Show whether an explanation came from rules, AI or both.

## 12. Database and data management

**Proposed logical entities:**

| Entity | Main fields |
|---|---|
| `messages` | Internal ID, provider reference, account reference, timestamps, selected metadata |
| `analyses` | Message ID, mode, risk, completion, versions, timings, limitations |
| `findings` | Analysis ID, source, category, rule ID, evidence and contribution |
| `model_runs` | Analysis ID, model digest, configuration hash, validity and timings |
| `evaluation_runs` | Dataset/split hash, commit, configuration, aggregate metrics |
| `settings` | Non-secret preferences and retention configuration |

One message can have multiple analyses; one analysis can have multiple findings. Preserve reanalysis as a new version rather than silently overwriting historical results.

Minimise stored content. Decide whether history requires full bodies or only selected evidence. Default retention duration and automatic deletion remain Open. OAuth tokens belong in a separate protected credential mechanism, preferably the operating-system credential store, not in analysis tables.

SQLite is not encrypted by default. Document what is actually protected, protect local files using OS controls and do not claim application-level encryption unless implemented and tested. Deletion removes active application records; guaranteed forensic erasure of SQLite pages or backups is outside the MVP claim.

## 13. Security and privacy

| Threat | Required design response | Verification |
|---|---|---|
| Email prompt injection | Treat content as data; no tools for the core model; validate evidence | Injection fixtures cannot invoke actions |
| Malicious HTML and tracking | Inert rendering; no remote content or auto-navigation | Script/image/link fixtures |
| Forged authentication headers | Trust-boundary-aware parsing | Duplicated and forged header fixtures |
| Token disclosure | Protected storage and redacted errors/logs | Check logs, API responses and Git exclusions |
| Local API abuse | Loopback binding, restricted origins, session/request protection and Host checks | Requests from disallowed contexts are rejected |
| Resource exhaustion | Bounded inputs, queue, timeouts and output caps | Oversized/malformed input tests |
| Model fabrication | Evidence validation and distinct source labels | Unsupported claims are rejected or flagged |

Local deployment reduces external AI disclosure but does not prevent compromise of the user's computer. Verify that configured inference endpoints remain local. No external reputation service should receive email URLs without an explicit design change and privacy review.

## 14. Performance measurement and evaluation

### 14.1 Detection metrics

Treat phishing as the positive class. Report the confusion matrix and class counts before aggregate metrics.

- Precision = TP / (TP + FP).
- Recall = TP / (TP + FN).
- F1 = 2 × precision × recall / (precision + recall).
- False-positive rate = FP / (FP + TN).
- False-negative rate = FN / (FN + TP).
- Accuracy = (TP + TN) / total; supplementary because class imbalance can make it misleading.

Define how Medium maps to a binary positive before final testing. Optionally report both predeclared operating points: Medium-or-High positive and High-only positive. Handle zero denominators explicitly. Report uncertainty intervals where feasible and never discard failed analyses without reporting them.

### 14.2 System and efficiency metrics

| Measurement | Method and reporting |
|---|---|
| Retrieval time | Time provider requests separately from local analysis |
| Rule latency | Monotonic timer around deterministic checks |
| Inference latency | Client-observed wall time; separate cold and warm runs |
| End-to-end latency | Start of assessment request to usable final result |
| RAM | Sample relevant process trees; report baseline and peak with sampling interval |
| GPU use | Sample dedicated VRAM and utilisation; distinguish baseline, peak and other processes |
| Escalation rate | Automatically AI-routed messages / all assessed messages |
| Gate misses | True phishing messages skipped by the automatic AI gate |
| Reliability | Timeouts, parse failures, invalid outputs and rejected evidence |
| Throughput | Completed messages per minute under a declared workload |

Report sample count, median and p95 latency. A small sample makes tail estimates unstable, so state the sample size. Record email length, concurrency, model residency and queue time. Start with one inference at a time on the 4 GB GPU.

Ollama exposes timing and token-count fields that can support diagnosis; client timing remains the end-to-end measure. Tokens per second may be calculated from generated token count and generation duration when available. See R5.

### 14.3 Explanation quality

Use a predefined 1–5 rubric for **clarity**, **usefulness** and **evidence support**. Anchor scores: 1 = unclear, impractical or unsupported; 3 = understandable with gaps; 5 = clear, actionable and supported. Also count unsupported claims and incorrect evidence links separately so a fluent explanation cannot conceal factual errors.

Use the same selected cases for comparable explanation conditions. Record who rated outputs, whether condition labels were hidden and any rater disagreements. Without participant approval, use a documented researcher assessment and acknowledge its subjectivity.

## 15. Datasets and experimental design

Dataset names, licences, size and final class balance remain **Open**. Do not invent availability or assume authentic headers exist.

1. Register each source, licence, provenance, labels, collection period, language and header completeness.
2. Remove exact and near duplicates before splitting. Group related campaign/template examples together to reduce leakage.
3. Separate development/validation work from a held-out test set. Keep synthetic examples tagged and report their contribution.
4. Freeze preprocessing, prompts, rule weights, thresholds and model selection before final testing.
5. Run rule-only, LLM-only and automatic hybrid on the **same test messages**. LLM-only analyses every eligible message using the same declared input view, without rule findings.
6. Analyse disagreements, false positives, false negatives, gate misses and failures. Report body-only and header-complete subsets where appropriate.
7. If the test set is later used to tune the system, identify it as development data and obtain an untouched final test set where feasible.

For fair comparison, declare whether the LLM receives raw selected headers as well as the body. The hybrid may use rule findings, but the LLM-only baseline must not consume those derived findings. Keep model, prompt purpose, input budget and output policy as comparable as possible.

**Proposed experiment matrix:**

| Condition | Rules | AI routing | Main question |
|---|---|---|---|
| Rule-only | All test messages | None | Technical baseline |
| LLM-only | None | Every eligible message | Language-model baseline |
| Automatic hybrid | All test messages | Frozen gate | Quality and efficiency trade-off |
| Forced deep assessment | All test messages | Every eligible message | Diagnostic effect of bypassing the gate |

The fourth condition is supplementary. Count all test-message outcomes, including unavailable or failed model runs. Report completed-case metrics alongside completion rate and an explicit operational failure policy. Use matched repeated runs where feasible to characterise model variation; freeze the repeat count before final evaluation.

## 16. Testing and acceptance criteria

| Area | Essential cases | Acceptance evidence |
|---|---|---|
| OAuth | Consent cancellation, revocation, refresh failure, disconnect | No password collection; clear recovery; no credential leakage |
| Parsing | Plain text, HTML, multipart, encoding errors, missing headers | Safe bounded handling and explicit coverage |
| Rules | Positive fixtures plus realistic benign counterexamples | Stable expected findings and unknown states |
| AI contract | Valid/invalid JSON, nonexistent evidence, timeout | Invalid content cannot become trusted findings |
| Hybrid | Skip, escalation, manual deep scan and model disagreement | Reproducible routing and preserved technical evidence |
| UI | Selection, progress, evidence, history and deletion | Complete keyboard-usable core workflow |
| Security | Injection, active HTML, remote images and local API abuse | No execution, unapproved network fetch or secret disclosure |
| Evaluation | Stable split and all three core modes | Reproducible run records and complete denominators |

**Proposed initial acceptance gates:** All essential functional/security cases pass; all displayed evidence resolves to a source; failures are distinguishable from completed Low-risk results; all three evaluation modes produce traceable records. Detection and latency targets remain Open until pilot data supports realistic thresholds. No accuracy or speed result is claimed in this blueprint.

## 17. Development roadmap and progress

### 17.1 Evidence-based status

| Item | Status from supplied records |
|---|---|
| Proposal | Reported submitted on 22 October 2026 |
| Local model experiments | Reported Qwen3 and Gemma4 Scam trials |
| Deployment direction | Confirmed local application rather than browser extension |
| Architecture and diagrams | Approved to begin; completion not verified |
| Gmail integration, production rules and UI | Implementation not verified |
| Controlled evaluation | Planned; no final results supplied |

The independent RAG security lab in the logbook is separate from PhishGuard and must not be counted as its implementation.

### 17.2 Proposed delivery sequence

1. Baseline requirements, research questions, scope and design diagrams.
2. Build a safe synthetic-email vertical slice: parser → simple rule → result UI.
3. Integrate Gmail read-only access and protect credentials.
4. Expand and test rule families with benign counterexamples.
5. Add schema-validated local model analysis and failure handling.
6. Implement the frozen-candidate hybrid policy, history and deletion.
7. Run development benchmarks, select the model and refine thresholds.
8. Freeze the final configuration, conduct held-out evaluation and analyse errors.
9. Verify installation, complete report and prepare the demonstration.

Use Agile increments and a Kanban board: To Do, In Progress, Testing, Completed. Keep testing, refinement, documentation and the logbook active throughout. Retain the approved Gantt's milestones and timing; this sequence does not replace the submitted schedule or invent assessment dates.

## 18. Installation and deployment

**Target:** A local Windows application with a browser interface, backend, SQLite and local Ollama instance. A standalone installer or three-command setup is an aspiration, not a completed capability.

The final guide must specify supported OS, Python/Node/Ollama versions, disk and memory requirements, dependency installation, model download, Google Cloud test configuration, OAuth setup, configuration location, start/stop commands and reset instructions.

Provide `.env.example` with placeholders, pinned dependency files and synthetic demo fixtures. Keep actual secrets and private email data out of the repository. Document which parts need internet access and which can run using locally stored fixtures with no network.

Do not publish guessed setup commands before a repository exists and a clean-install rehearsal succeeds. Verify assessor access and deployment expectations with the supervisor/coordinator as required by the proposal.

## 19. Risks, limitations and open decisions

| Risk / decision | Planned response or decision basis |
|---|---|
| Rules miss phishing before AI routing | Measure gate misses on all phishing messages; tune only on development data |
| Dataset lacks trusted headers | Report coverage and separate comparable subsets |
| 4 GB VRAM limits inference | Benchmark quantisation/context trade-offs; bound concurrency |
| Long messages exceed context | Apply a recorded truncation policy and surface incomplete coverage |
| Model hallucinates | Validate evidence and count unsupported claims |
| OAuth setup complicates use | Pilot onboarding and distinguish academic testing from public release |
| Risk weights and thresholds | Select on development data; document and freeze |
| History content and retention | Minimise storage; choose and document defaults before release |
| Usability study access | Confirm applicable ethics process and recruitment feasibility |
| Periodic scanning expands scope | Deliver manual workflow first; review resource and consent implications |

Other open decisions: exact dataset, final model, API route implementation, token storage library, supported minimum hardware, numeric performance targets and packaging approach. Assign a decision date when each becomes a dependency.

## 20. Optional features and future work

- **P1: Restricted local agent.** Investigate requests for predefined checks only, with validated arguments and independently checked results. Compare benefit and overhead against the standard hybrid pipeline. No arbitrary shell execution or unrestricted browsing.
- **P2: Meta Prompt Guard 2.** Investigate suitability, licence, false positives, detection quality and overhead before integration. It is an additional control, not proof that injection is solved.
- **Periodic monitoring.** Explicit toggle, bounded polling, deduplication, backoff and resource controls.
- **Outlook integration.** Separate provider adapter and permission design after the Gmail MVP.
- **Additional languages or calibrated probabilities.** Require dedicated data and evaluation.

Optional work must not displace the three core evaluation modes, installation guide or final report.

## 21. Diagrams and documentation

| Diagram / artifact | Purpose | Priority |
|---|---|---|
| System context | User, local application, Google and trust boundaries | Core |
| Use case | Connect, select, assess, inspect, delete and disconnect | Core |
| Component architecture | Responsibilities and dependencies | Core |
| Analysis activity/flow | Parsing, rules, gate, model, validation and fallback | Core |
| Sequence diagram | One assessment including asynchronous results and errors | Core |
| Database ER diagram | Records, relationships and deletion | Core |
| Class diagram | Important interfaces and domain entities | Core design task |
| Deployment diagram | Local processes, endpoints and credential location | Core |
| Threat/data-flow diagram | Sensitive data, trust boundaries and controls | Recommended |
| UI wireframes | Setup, message list and results | Recommended |

Use editable draw.io sources where practical, with exported SVG/PNG copies for the report. Keep diagram terminology aligned with code. Store synthetic screenshots only; label mockups clearly. The Mermaid architecture above is a starting design, not a screenshot of an implemented system.

## 22. References and decision log

### 22.1 Source register

| ID | Source | Use |
|---|---|---|
| R1 | `Shatla_Osama_FYP-Proposal.pdf`, supplied attachment | Aim, 11 objectives, scope, stack, hardware and methodology |
| R2 | `PhishGuard_Logbook_Revised.pdf`, supplied attachment | Reported progress, experimental observations and agreed direction |
| R3 | [Google: Choose Gmail API scopes](https://developers.google.com/workspace/gmail/api/auth/scopes) | Read-only permission and scope classification |
| R4 | [Ollama: Structured outputs](https://docs.ollama.com/capabilities/structured-outputs) | JSON Schema output support and validation approach |
| R5 | [Ollama: Generate a response](https://docs.ollama.com/api/generate) | Runtime output and timing fields |

R3–R5 were consulted on 8 November 2026. Recheck documentation when implementing and pin tested versions. Source links support platform capabilities; the component boundaries, API routes and acceptance gates in this document are proposed project design. Literature-review references in R1 should be checked against their original publications before reuse; this document does not independently validate their statistics.

### 22.2 Decision register

| ID | Decision | Status | Rationale / next evidence |
|---|---|---|---|
| D01 | Local application | Confirmed | Agreed deployment direction in proposal/logbook |
| D02 | Gmail API with read-only OAuth | Confirmed | Authorised retrieval without collecting passwords |
| D03 | Rules-first conditional AI | Confirmed direction | Resource efficiency; gate recall must be measured |
| D04 | Final local model | Open | Controlled development benchmark |
| D05 | Scoring and escalation policy | Open | Development-set trade-offs and coverage |
| D06 | SQLite history schema and retention | Proposed / Open | Data minimisation and UI requirements |
| D07 | Periodic monitoring | Optional | Core workflow completion and resource measurements |

For each later decision record date, alternatives, rationale, evidence link and consequences. Update this register when changing a choice rather than leaving conflicting instructions in the document.

## 23. Research questions and contribution

**Proposed research questions:**

- **RQ1:** How does hybrid detection compare with rule-only and LLM-only detection on the same held-out emails?
- **RQ2:** How much inference time and resource demand does conditional routing save, and what phishing cases does it miss?
- **RQ3:** How clear, useful and evidence-supported are the explanations?
- **RQ4:** What model/settings offer a defensible quality/performance trade-off on the recorded laptop?

The contribution is an implemented and evaluated combination of technical email evidence, local language analysis and understandable explanations on consumer hardware. Do not claim a new detection algorithm or superiority before the results support it.

A negative result remains useful: for example, conditional routing may save time while reducing recall. Report that trade-off and the conditions in which it occurs.

## 24. API contracts and processing states

**Proposed routes; not implemented contracts:**

| Method and route | Purpose |
|---|---|
| `GET /health` | Backend and model readiness without secrets |
| `POST /auth/gmail/start` | Begin the configured OAuth flow |
| `GET /auth/gmail/callback` | Complete consent with state validation |
| `DELETE /auth/gmail` | Disconnect and remove local credentials |
| `GET /emails` | Paginated message metadata |
| `POST /analyses` | Create bounded analysis job for message IDs and mode |
| `GET /analyses/{id}` | Return progress/result with coverage and versions |
| `GET /history` | Paginated local assessment history |
| `DELETE /history/{id}` | Remove an assessment and dependent records |

OAuth callback details depend on the chosen installed-app flow. Validate the flow before treating the example route as final.

A result contract should include analysis/message references, mode, processing status, nullable risk, AI state, findings, explanation, recommended actions, limitations, timing and version metadata. Keep job status separate from risk.

**Proposed job states:** `queued`, `retrieving`, `parsing`, `rules_running`, `ai_running`, `validating`, `completed`, `partial`, `failed`, `cancelled`. Not every job visits `ai_running`. Preserve terminal status on refresh; do not duplicate analyses inadvertently when a client retries.

## 25. Failure handling and recovery

| Condition | Required behaviour |
|---|---|
| Consent denied or revoked | Explain that connection is unavailable; offer reconnect |
| Gmail unavailable / rate-limited | Bounded retry/backoff; preserve selection; show error |
| Unsupported body / missing headers | Continue only where meaningful; record reduced coverage |
| Ollama unavailable / insufficient memory | Return existing rule findings as partial when AI was required |
| Invalid model output | Allow at most a documented bounded retry; otherwise reject AI contribution |
| Input exceeds configured bounds | Reject or truncate under recorded policy; inform the user |
| Database write fails | Distinguish assessment result from failure to save history |
| Repeated selection / restart | Deduplicate retrieval and recover job state without losing provenance |

Logs should carry analysis IDs, stage names, durations and redacted error codes. Keep full email content, tokens and model prompts out of ordinary logs. Diagnostic capture must be deliberate and use synthetic data where possible.

## 26. Configuration and reproducibility

Store non-secret settings in a versioned configuration template. Include rule-set version, score thresholds, escalation policy, model tag/digest, context and output caps, inference timeout, prompt/schema versions, input limits, concurrency, retention and UI defaults.

Each evaluation manifest should record:

- Git commit and dependency versions.
- OS, CPU, RAM, GPU/driver and Ollama version.
- Model digest, quantisation, prompt, schema and settings.
- Dataset source/version, split manifest, hashes and preprocessing policy.
- Random seed where supported; do not assume this guarantees deterministic inference.
- Cold/warm state, repetition count, run order, sampling interval and failure policy.

Store per-message outcomes in machine-readable CSV/JSONL and aggregate results in a separate report. Preserve a frozen final configuration and link every chart to its producing run. Use synthetic or properly authorised data in public reproducibility examples.

## 27. Repository structure and engineering workflow

**Proposed directories:**

| Path | Contents |
|---|---|
| `frontend/` | React interface and component tests |
| `backend/app/api/` | Request handlers and validation |
| `backend/app/email/` | Gmail adapter and parsing |
| `backend/app/detection/` | Rules, aggregation and routing |
| `backend/app/llm/` | Ollama adapter, prompts and schemas |
| `backend/app/storage/` | Local database access and migrations |
| `backend/tests/` | Unit, integration and security fixtures |
| `evaluation/` | Runner, manifests and non-sensitive outputs |
| `docs/` | Blueprint, diagrams, decisions and guides |
| `data/synthetic/` | Safe example emails for demos/tests |

Ignore secrets, tokens, private datasets, user databases, local model files and generated caches. Add a licence only after confirming the intended distribution and third-party obligations.

Work in small, reviewable increments. Each completed task should identify the requirement, implementation and meaningful validation. Keep the Kanban board and logbook current. Repository creation, commits and uploads are outside this document-creation task; no repository implementation is claimed here.

## 28. Ethics and participant feedback

Use synthetic or appropriately licensed messages for routine development. Private Gmail content must not appear in public commits, screenshots, reports or shared fixtures. Redact identifiers while preserving the information needed for an experiment.

Before recruiting users or collecting participant responses, confirm the applicable university ethics and consent requirements. Define participation, collected data, storage, withdrawal and anonymisation. Do not send simulated phishing to real recipients as part of this prototype.

If participant work is unavailable, evaluate explanation quality with a transparent researcher rubric and clearly state the limitation. Avoid claims that the application changes real-world user behaviour without an appropriate study.

## 29. Definition of done and demonstration

Core delivery is complete when:

- [ ] Read-only Gmail connection, selection and disconnect work on the supported setup.
- [ ] Parser and rules produce traceable evidence with explicit unknown states.
- [ ] Local AI output is bounded, validated and attributable to the input.
- [ ] Automatic hybrid routing and manual deep assessment behave as documented.
- [ ] UI shows risk, evidence, recommended actions, completion and coverage.
- [ ] Local history, deletion and credential handling are verified.
- [ ] Core functional/security tests pass and known defects are recorded.
- [ ] Three core modes are evaluated on the same held-out messages.
- [ ] Detection, explanation, latency, resource and failure results are reported honestly.
- [ ] A clean installation rehearsal succeeds and assessor access is confirmed.
- [ ] Final documentation, diagrams, report, logbook and synthetic demo are available.

**Proposed demonstration cases:** A benign routine message; credential phishing; a legitimate message with a confusing sender/Return-Path difference; missing authentication evidence; an injection attempt; and model unavailability. Show what the system observed, how the result was produced and what it could not verify.

## 30. Immediate next actions

1. Confirm MVP priorities and retain the 11-objective mapping from the submitted proposal.
2. Draw the context, use case and analysis-flow diagrams from this blueprint.
3. Register dataset candidates and establish safe synthetic fixtures.
4. Specify the normalised email, finding and analysis-result schemas.
5. Implement the smallest parser/rule/result-screen vertical slice.
6. Pilot Gmail setup and secure credential storage using a test account.
7. Benchmark model candidates before setting final speed and detection targets.

After each development session, update only the affected requirements, decisions, progress and evidence links. Keep this file as the specification; store raw experiment logs and lengthy literature notes separately.

## 31. Glossary

| Term | Meaning in this project |
|---|---|
| SPF | Sender Policy Framework; checks permitted sending infrastructure for an envelope identity |
| DKIM | DomainKeys Identified Mail; domain-associated cryptographic message signature |
| DMARC | Domain-based Message Authentication, Reporting and Conformance; alignment/policy using SPF and/or DKIM |
| OAuth | Authorised access without collecting the user's Gmail password |
| LLM | Large language model used for local language analysis |
| Hybrid | Combined deterministic rules and validated model findings |
| Escalation gate | Policy deciding whether automatic AI processing is required |
| Evidence | Source-linked observation supporting a finding |
| False positive | Legitimate email classified as phishing under the declared threshold |
| False negative | Phishing email classified as negative under the declared threshold |
| Held-out test set | Data reserved for final evaluation rather than tuning |
| p95 latency | Time at or below which approximately 95% of measured runs complete |
| MVP | Minimum complete version delivering the core workflow |
