# Sprint Planning for AI Delivery

## Sprint Types

- Discovery sprint: validate data access, feasibility, and risk.
- Foundation sprint: ingestion, schemas, evaluation harness, and CI.
- Model sprint: prompts, retrieval, extraction, or classifier experiments.
- Hardening sprint: security, observability, review gates, cost controls.
- Release sprint: runbook, stakeholder signoff, rollout, monitoring.

## AI-Specific Sprint Checklist

- Evaluation dataset updated.
- Prompt/model/config changes versioned.
- Regression tests defined before tuning.
- Monitoring and rollback tasks included.
- Human review workflow tested.

## Anti-Patterns

- Shipping a demo prompt as production logic.
- Optimizing model output without a golden dataset.
- Treating latency, cost, and observability as post-release tasks.
