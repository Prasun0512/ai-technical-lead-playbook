# AI Technical Lead Playbook

Practical leadership playbook for planning, reviewing, governing, and operating
enterprise AI/ML and GenAI delivery programs.

This repository is intentionally written as a leadership artifact rather than a
demo app. It documents how an AI Technical Lead or Solution Architect can guide
teams from idea discovery through production readiness without relying on fake
claims, private client details, or unverifiable metrics.

## Leadership Operating Model

```mermaid
flowchart LR
  Intake[Business Intake] --> Discovery[AI Feasibility Discovery]
  Discovery --> Design[Architecture Review]
  Design --> Delivery[Sprint Delivery]
  Delivery --> Eval[Evaluation and Quality Gates]
  Eval --> Release[Production Readiness Review]
  Release --> Ops[Operations and Feedback Loop]
  Ops --> Discovery
```

## What This Demonstrates

- Technical leadership beyond individual coding tasks
- AI delivery lifecycle ownership
- Architecture review discipline
- Code, prompt, and evaluation standards
- Risk management and production readiness thinking
- Cross-functional collaboration with product, security, operations, and business teams

## Playbook Index

| Area | Document |
| --- | --- |
| Project Planning | [Project planning](playbooks/project-planning.md) |
| Sprint Planning | [Sprint planning](playbooks/sprint-planning.md) |
| AI Delivery Lifecycle | [AI delivery lifecycle](playbooks/ai-delivery-lifecycle.md) |
| Team Structure | [Team structure](playbooks/team-structure.md) |
| Code Review | [Code review standards](standards/code-review-standards.md) |
| Prompt Engineering | [Prompt engineering standards](standards/prompt-engineering-standards.md) |
| LLM Evaluation | [LLM evaluation standards](standards/llm-evaluation-standards.md) |
| Risk Management | [Risk management](governance/risk-management.md) |
| Architecture Reviews | [Architecture review process](governance/architecture-review-process.md) |

## Expected Leadership Signals

- Converts ambiguous AI requests into scoped delivery plans.
- Defines evaluation before production release.
- Separates prototype success from production readiness.
- Establishes review gates for security, privacy, observability, and cost.
- Builds repeatable team practices for AI systems.

## Non-Goals

- No private company process disclosure.
- No claims about team size or business impact that cannot be defended.
- No generic Agile boilerplate without AI-specific operating controls.
