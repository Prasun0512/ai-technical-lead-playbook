# Prompt Engineering Standards

## Prompt Ownership

Prompts are production artifacts. They should be versioned, reviewed, tested,
and tied to evaluation outcomes.

## Required Prompt Metadata

- Purpose and workflow owner
- Input schema
- Output schema
- Safety constraints
- Example inputs and expected outputs
- Known failure modes

## Guardrails

- Do not ask the model to infer facts not present in context.
- Require citations for knowledge answers.
- Use structured output for automation workflows.
- Avoid exposing secrets or private user data in prompts.
