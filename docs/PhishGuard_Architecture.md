# PhishGuard Architecture

## Project summary

PhishGuard is a proposed locally hosted application that helps Gmail users assess potentially suspicious email. It combines deterministic email and URL checks with optional local language-model analysis, then presents a risk assessment with supporting evidence, a plain-language explanation, recommended actions, and any assessment limitations.

Gmail access uses Google's OAuth and Gmail API. Email processing, rule evaluation, local AI inference, and assessment history are intended to remain on the user's computer. The system is an assessment aid, not a guarantee that an email is safe.

This document collects the current architecture and workflow diagrams. They describe the intended design and do not, by themselves, prove that every component has been implemented.

## Architecture at a glance

1. The user connects Gmail through read-only OAuth.
2. The backend retrieves a configured batch of messages and parses their content and headers.
3. The rule engine checks each message and records evidence.
4. If the escalation policy requires it—or the user requests deeper analysis—the backend sends bounded input to the local Ollama model.
5. The backend validates model output, combines it with rule findings, calculates a risk assessment, and records the result and limitations.
6. The interface displays each assessment and a batch summary.

The configured-batch workflow follows the user stories: individual message selection is not required. The project blueprint should be reconciled with this requirement where it still describes selecting messages manually.

## Main components and boundaries

| Component | Responsibility |
|---|---|
| React + TypeScript interface | Gmail connection, batch progress, assessment details, history, and privacy controls |
| Python / FastAPI backend | Request handling, orchestration, escalation decisions, output validation, and failure handling |
| Gmail integration and parser | Read-only retrieval; extraction and normalization of message bodies, headers, senders, and URLs |
| Rule and risk engine | Reproducible technical checks, evidence aggregation, and risk assessment |
| Ollama and local LLM | Local analysis of social-engineering language and structured explanation |
| SQLite and configuration | Local assessment history, processing records, and versioned detection/model settings |
| Google OAuth and Gmail API | External services used for consent and read-only message retrieval |

The optional restricted agent and prompt-injection detector are not required for the core workflow. If enabled, they must be bounded and validated by the backend; an email must never be treated as permission to execute arbitrary actions.

## Diagrams

### 1. Proposed system architecture

Shows the presentation, application, local AI/security, and local data/configuration layers, as well as the external Google boundary. The bottom summary line captures the intended processing path.

![PhishGuard proposed system architecture](./System-Architicture.png)

### 2. Core use-case diagram

Shows the main user, automated controller, and administrator/maintainer interactions. Core assessment includes rule checks and risk generation; local AI is conditional on escalation criteria.

![PhishGuard core use-case diagram](./UseCaseDiagram.png)

### 3. Core assessment sequence

Shows Gmail authorization and retrieval, per-message parsing and rule evaluation, conditional local AI analysis, output validation, result persistence, and history retrieval.

![PhishGuard core workflow sequence](./flowchart.drawio.png)

### 4. Hierarchical task analysis

Breaks down the primary goal into user, assessment, and configuration tasks. The right-hand section marks restricted-agent assessment and prompt-injection screening as optional.

![PhishGuard hierarchical task analysis](./HTA-Diagram.drawio.png)

### 5. Optional capabilities use-case diagram

Details the optional prompt-injection screening and restricted AI-agent assessment, including administrator configuration and validation responsibilities.

![Optional AI agent and prompt-injection use cases](./UsecaseDiagram-Optional.drawio.png)

### 6. Optional-capabilities assessment sequence

Extends the core sequence with optional injection screening and restricted-agent checks. It shows the policy decision, bounded predefined checks, validation, and fallback to rule findings when optional analysis is skipped or fails.

![PhishGuard optional-capabilities workflow sequence](./flowchart+optionalObjectives.drawio.png)

## Scope and interpretation

- The core design is rules-first: every retrieved message is screened by the rule engine; local AI is conditional rather than automatic for every message.
- AI output is advisory and must be validated and combined with technical evidence. A failed required AI stage should be reported as partial or failed, not as a completed low-risk assessment.
- Optional diagrams describe capabilities beyond the core pipeline. They should not be read as proof that an agent or injection detector is currently enabled.
- The architecture is local-first, but Gmail authorization and message retrieval still involve Google. Initial installation and model downloads may also require internet access.

## Related documentation

- [Project blueprint](./PhishGuard_Project_Blueprint.md)
- [User stories](./PhishGuard_User_Stories.md)
