# Architecture principles

Guidance for structuring systems so they stay changeable under real enterprise constraints.

## 1. Boundaries first

Draw clear boundaries around domains, teams, and failure domains before choosing frameworks. A good boundary lets one part change without forcing everything else to move.

Prefer:

- Explicit contracts between components
- Ownership of data and behavior on one side of a boundary
- Synchronous calls only where latency and coupling are acceptable

## 2. Design for change at the edges

Core domain logic should be insulated from UI frameworks, cloud SDKs, and vendor APIs. Adapters absorb churn; the center holds the business meaning.

## 3. Contracts are architecture

APIs, events, schemas, and SLAs are architectural artifacts. Version them, document them, and treat breaking changes as deliberate releases — not side effects of a refactor.

## 4. Consistency is a choice, not a default

Strong consistency, eventual consistency, and “human consistency” (ops fixes it) each have costs. State the consistency model for every important workflow.

## 5. Failure is a normal path

Timeouts, retries, poison messages, partial outages, and bad data will happen. Architecture must name the degradation strategy: fail closed, fail open, queue, or compensate.

## 6. Separate control plane from data plane

Configuration, orchestration, and policy should not share fate with high-volume processing paths. Keep administrative and runtime concerns distinguishable.

## 7. Optimize for the constraint that hurts

Latency, cost, compliance, team size, or vendor lock-in — pick the real constraint and optimize for it. Premature generality is often more expensive than a focused design.

## 8. Diagrams are part of the design

If you cannot sketch the runtime path, trust boundaries, and data ownership on one page, the architecture is not ready to build.

See also: [Cloud-native](cloud-native.md), [Enterprise integration](enterprise-integration.md).
