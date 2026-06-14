# AI Delivery Lifecycle

```mermaid
flowchart TD
  Idea[Idea Intake] --> Feasibility[Feasibility and Data Review]
  Feasibility --> Baseline[Deterministic Baseline]
  Baseline --> AI[AI / LLM Prototype]
  AI --> Eval[Evaluation Harness]
  Eval --> Pilot[Controlled Pilot]
  Pilot --> Harden[Security and Ops Hardening]
  Harden --> Release[Production Release]
  Release --> Monitor[Monitoring and Feedback]
```

## Key Controls

- Start with deterministic baselines where possible.
- Define evaluation before prompt/model iteration.
- Require review for high-impact or low-confidence outputs.
- Track cost and latency from the pilot stage onward.
- Convert production failures into regression tests.
