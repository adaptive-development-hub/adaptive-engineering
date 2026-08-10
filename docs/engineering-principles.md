# Engineering principles

How Adaptive Development engineers make decisions. These are defaults, not dogma — break them deliberately, and document why.

## 1. Outcomes over activity

Ship working capability that a business can operate, measure, and change. Busywork, ceremony, and “tech for tech’s sake” are failure modes.

Ask: *What decision or workflow is better after this change?*

## 2. Clarity beats cleverness

Prefer designs that a teammate can understand in one sitting. Clever abstractions earn their keep only when they reduce real complexity — not when they hide it.

## 3. Make the hard parts explicit

Integration boundaries, failure modes, data ownership, and operational ownership are where systems break. Surface them early in design; do not bury them in implementation detail.

## 4. Prefer reversible decisions

Choose options that are cheap to undo when uncertainty is high. Irreversible choices (data models, public APIs, security boundaries) deserve more scrutiny than tooling preferences.

## 5. Operability is part of the design

If you cannot observe it, recover it, or hand it over, it is not done. Logging, metrics, alerts, runbooks, and deployment paths are first-class deliverables.

## 6. Security and privacy by default

Least privilege, least data, least exposure. Treat credentials, PII, and tenant boundaries as non-negotiable constraints — not backlog items.

## 7. Automate the boring, review the consequential

CI, tests, and infrastructure-as-code remove toil. Architecture, data contracts, and production incidents still need human judgment.

## 8. Leave the path better than you found it

Every engagement should produce reusable knowledge: a pattern, a diagram, a principle update, or a clearer failure story. Capture it here when it is not client-specific.

## How to use these principles

- In design reviews: pick the two or three principles most at risk and discuss them explicitly.
- In retrospectives: ask which principle we violated and what we would change next time.
- When contributing here: new patterns should reinforce at least one principle, not contradict the set silently.
