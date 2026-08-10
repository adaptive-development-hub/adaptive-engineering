# Adaptive Engineering

**Adaptive Development’s engineering handbook.**

This repository holds general engineering knowledge that is not tied to a particular client, product, or vendor. It is how we think, design, and deliver — written down so teams can reuse judgment, not reinvent it.

It is not a dump of sample code. Code here exists only to illustrate a principle or pattern already explained in prose.

## Why this exists

Client work produces hard-won knowledge: how to integrate systems safely, how to design for failure, how to put AI into production without theater. That knowledge evaporates when it lives only in a ticket, a Slack thread, or one engineer’s head.

This handbook gives that knowledge a durable home — reusable across engagements, reviewable by peers, and independent of any one account.

## What belongs here

| Belongs | Does not belong |
|---------|-----------------|
| Principles that guide decisions | Client-specific designs or credentials |
| Patterns with trade-offs and failure modes | Vendor marketing or tutorial clones |
| Diagrams that clarify architecture | One-off scripts with no explanation |
| Minimal examples that teach a pattern | Full products or delivery codebases |

If removing the client name and vendor SKUs would still leave something useful, it probably belongs here.

## Structure

```
adaptive-engineering/
├── docs/                 # Principles and shared vocabulary
├── patterns/             # Named patterns with context and trade-offs
│   ├── integration/
│   ├── event-driven/
│   ├── api/
│   ├── data/
│   └── ai/
├── examples/             # Small, illustrative implementations
├── diagrams/             # Architecture and sequence diagrams
└── .github/              # Contribution and security guidance
```

### Docs

Foundational thinking. Read these before adding a pattern.

- [Engineering principles](docs/engineering-principles.md)
- [Architecture principles](docs/architecture-principles.md)
- [Cloud-native](docs/cloud-native.md)
- [AI engineering](docs/ai-engineering.md)
- [Enterprise integration](docs/enterprise-integration.md)

### Patterns

Reusable approaches organized by concern. Each pattern should state **context**, **problem**, **approach**, **trade-offs**, and **when not to use it**.

### Examples

Thin implementations that demonstrate a pattern. Prefer clarity over completeness.

### Diagrams

Source-of-truth diagrams (Mermaid, PlantUML, or SVG). Prefer text formats that review well in pull requests.

## How to use this handbook

1. **Orient** — Start with `docs/` when framing a design or reviewing an approach.
2. **Apply** — Reach for a pattern when the problem matches; adapt it, don’t copy blindly.
3. **Contribute** — After a hard problem is solved in delivery, extract the general lesson here.

## Contributing

See [CONTRIBUTING.md](.github/CONTRIBUTING.md). Prefer small, reviewable additions that teach something durable.

## License

See [LICENSE](LICENSE).
