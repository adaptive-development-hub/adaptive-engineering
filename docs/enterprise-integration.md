# Enterprise integration

How we connect systems of record, channels, and platforms without creating fragile spaghetti — or a second system of record by accident.

## Intent

Integration moves data and commands across boundaries **reliably**, **observably**, and **with clear ownership**. The goal is durable flow, not maximum number of connectors.

## Principles

### Own the contract, not the other system

You rarely control both ends. Design for the partner’s constraints: batch windows, limited APIs, awkward schemas, and partial outages. Document assumptions about the other side.

### Prefer explicit interfaces over shared databases

Sharing a database couples release cycles and obscures ownership. Prefer APIs, events, files, or messages with documented schemas — even when “just read their table” feels faster.

### Idempotency and correlation are table stakes

Retries will happen. Every command and message path needs an idempotency story and correlation IDs that survive hops across middleware.

### Map canonical meaning carefully

Canonical models help — until they become a dump of every field from every system. Model the *shared language* needed for the flows you run, and isolate quirks at the edges.

### Choose sync vs async deliberately

Synchronous calls fit user-driven, low-latency needs with clear failure to the caller. Asynchronous messaging fits load leveling, fan-out, and partner systems that cannot be up 24/7. Mixing them without a plan creates hidden timeouts and duplicate work.

### Passive middleware when the enterprise already has an OMS/ESB

Do not invent a parallel integration platform when the client’s estate already has one. Extend and observe; compete only when the existing plane cannot meet the requirement.

### Observability across the hop

A flow is not healthy because each node is green. Trace business identifiers (order, shipment, invoice) end-to-end; alert on freshness and backlog, not only HTTP 500s.

### Compensating actions over distributed transactions

Cross-system ACID is usually unavailable. Prefer choreography with compensations, or orchestration with explicit saga steps and human escalation paths.

## Anti-patterns

- Point-to-point sprawl with no inventory of flows
- Silent drops (errors swallowed, no dead-letter, no replay)
- Big-bang cutovers with no dual-run or reconciliation
- Encoding business logic only inside opaque vendor maps with no tests

## Related

- [Architecture principles](architecture-principles.md)
- Patterns under `patterns/integration/` and `patterns/event-driven/`
