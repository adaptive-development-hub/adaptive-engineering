# AI engineering

How we put AI into production systems — as capability with ownership, not as demos that cannot be operated.

## Intent

AI features should improve a measurable workflow (assist, classify, extract, route, summarize) under explicit quality, cost, and risk controls.

## Principles

### Start from the workflow, not the model

Name the user, the decision, the acceptable error, and the fallback before choosing a model or agent framework. Model choice is secondary to problem framing.

### Treat prompts and tools as contracts

Prompts, tool schemas, and retrieval corpora are versioned interfaces. Change them with the same care as API changes: review, evaluate, roll forward or back.

### Evaluation is mandatory

Ship with a baseline evaluation set: golden examples, failure cases, and regression checks. “Looks good in chat” is not a release criterion.

### Human oversight where stakes are high

For irreversible or regulated actions, require confirmation, dual control, or post-hoc review. Autonomy is earned per workflow, not granted globally.

### Bound cost, latency, and blast radius

Rate limits, token budgets, timeouts, and scoped credentials are part of the design. Unbounded agent loops are an outage waiting to happen.

### Grounding and provenance matter

When answers depend on enterprise data, show sources or retain enough provenance to audit. Hallucinated certainty is worse than a clear “I don’t know.”

### Separate experiment from production path

Exploration notebooks and prototype agents must not share production credentials or write paths. Promote through the same gates as any other service.

### Privacy and tenancy are non-negotiable

Do not leak cross-tenant data into context windows. Minimize PII in prompts and logs; redact where retention is required.

## Anti-patterns

- Agents with write access and no evaluation harness
- Single prompt living only in a developer’s machine
- Replacing deterministic integrations with probabilistic guesses
- Ignoring failure modes (timeouts, tool errors, empty retrieval)

## Related

- [Engineering principles](engineering-principles.md)
- Patterns under `patterns/ai/`
