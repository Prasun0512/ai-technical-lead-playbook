# Code Review Standards

## Review Focus

- Clear boundaries between orchestration, model adapters, tools, and persistence.
- Deterministic tests for non-deterministic AI behavior.
- No secrets, credentials, or private data in source control.
- Structured logs with request IDs and safe redaction.
- Error handling, retries, and review routing for failed AI steps.

## AI-Specific Review Questions

- Is the model output schema validated?
- Are prompts and evaluation examples versioned?
- What happens when retrieval returns weak context?
- Can the system explain why an answer or action was produced?
- Is there a human approval path for sensitive operations?
