# Patterns

Named approaches we reuse across engagements. Each pattern is a decision aid — not a mandate.

## What a pattern document should include

1. **Name** — stable, searchable title  
2. **Context** — when this situation arises  
3. **Problem** — the tension to resolve  
4. **Approach** — how we typically solve it  
5. **Trade-offs** — what we gain and give up  
6. **Failure modes** — how it breaks in production  
7. **When not to use** — explicit non-goals  
8. **Related** — links to principles, diagrams, examples  

Optional: a minimal example under `examples/` and a diagram under `diagrams/`.

## Categories

| Category | Focus |
|----------|--------|
| [integration/](integration/) | Connecting systems, middleware, B2B/EDI-style flows |
| [event-driven/](event-driven/) | Messaging, async workflows, choreography |
| [api/](api/) | HTTP/RPC contracts, versioning, gateways |
| [data/](data/) | Persistence, sync, consistency, pipelines |
| [ai/](ai/) | Production AI, agents, evaluation, grounding |

## Rules of thumb

- Prefer one clear idea per document.
- Name trade-offs honestly; a pattern that “always wins” is marketing.
- Strip client names, account details, and proprietary payloads before publishing.
- Link back to `docs/` principles so patterns stay anchored to shared judgment.
