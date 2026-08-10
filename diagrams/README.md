# Diagrams

Architecture and sequence diagrams that support docs and patterns.

## Preferences

1. **Text-first** — Mermaid (`.mmd` or fenced blocks in Markdown) or PlantUML so diffs review cleanly in pull requests.
2. **One concern per diagram** — runtime path, trust boundary, or data ownership; avoid kitchen-sink posters.
3. **Named and linked** — reference the diagram from the doc or pattern it serves.

## Layout

```
diagrams/
└── <topic>/
    └── <name>.md   # or .mmd / .puml
```

## Conventions

- Label trust boundaries and external systems clearly.
- Prefer business identifiers in sequence diagrams (order id, shipment id) over anonymous “msg”.
- Keep client and vendor names out unless the diagram is explicitly about a generic industry shape (e.g. “OMS”, “ERP”).

_No diagrams yet._
