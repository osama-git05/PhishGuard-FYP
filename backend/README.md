# Backend

Contains the Python/FastAPI application and its tests.

## Purpose

- Secure Gmail connection through read-only OAuth.
- Automatically retrieve and process a configured batch of emails.
- Parse email content, run detection rules and use the local LLM when required.
- Validate findings, calculate risk and store assessment history in SQLite.
- Keep credentials and private email data protected locally.

## Target structure

- `app/api/`: API routes and request/response schemas
- `app/email/`: Gmail integration and email parsing
- `app/detection/`: Rules, evidence aggregation and risk scoring
- `app/llm/`: Ollama integration, prompts and output schemas
- `app/storage/`: Database access and migrations
- `tests/`: Unit, integration and security tests

Manual message selection is deferred; batch retrieval will remain the core workflow.
