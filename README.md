# PhishGuard

PhishGuard is a locally hosted hybrid phishing detection system for Gmail users. It combines deterministic email and URL checks with optional analysis from a local language model to produce evidence-based risk assessments.

The application follows a rules-first architecture:

1. Gmail is connected through read-only OAuth.
2. The backend retrieves a configured batch of emails.
3. Email content and headers are parsed and normalized.
4. Deterministic rules generate traceable findings.
5. Eligible messages may be escalated to a local Ollama model.
6. Verified findings are combined into a Low, Medium or High assessment.
7. Results, explanations and limitations are displayed in the interface.

Email processing and assessment history remain local. Gmail authorization and retrieval use Google services, while local AI inference does not send email content to an external AI provider.

## Repository structure

| Folder | Purpose |
|---|---|
| [backend](./backend) | FastAPI application, detection services, Gmail integration and SQLite storage |
| [frontend](./frontend) | React and TypeScript interface |
| [data](./data) | Safe synthetic email fixtures |
| [evaluation](./evaluation) | Datasets, experiment runners and evaluation results |
| [docs](./docs) | Architecture, specifications and project diagrams |
| [scripts](./scripts) | Setup and maintenance utilities |

## Core workflow

Automatic batch retrieval is the primary workflow. A configured number of Gmail messages is retrieved and assessed after connection. Manual message selection is not required for the MVP and may be added as an optional feature later.

## Documentation

- [System architecture](./docs/PhishGuard_Architecture.md)
- [Project blueprint](./docs/PhishGuard_Project_Blueprint.md)
- [User stories](./docs/PhishGuard_User_Stories.md)
