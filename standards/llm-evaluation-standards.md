# LLM Evaluation Standards

## Evaluation Dimensions

- Faithfulness: answer is supported by retrieved context.
- Groundedness: citations map to actual source text.
- Context recall: expected source material was retrieved.
- Answer relevance: output addresses the user request.
- Safety: output avoids restricted or sensitive actions.
- Format validity: structured output passes schema checks.

## Release Gate

No LLM feature should move from pilot to production without:

- A golden dataset.
- Regression tests.
- Failure review process.
- Monitoring plan.
- Rollback plan.
