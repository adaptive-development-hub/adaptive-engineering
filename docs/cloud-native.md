# Cloud-native

How we approach platforms that run on managed cloud infrastructure — without treating “cloud-native” as a checklist of buzzwords.

## Intent

Use the cloud to improve **speed of change**, **operability**, and **elastic capacity** — not to recreate a data center with more YAML.

## Principles

### Prefer managed services when they fit the risk profile

Managed databases, queues, identity, and observability reduce undifferentiated toil. Adopt them when the service’s failure modes and limits are understood and acceptable.

Do not adopt a managed service solely because it is new; adopt it because the operational burden shifts in our favor.

### Design for ephemerality

Compute instances come and go. Persist state in durable stores, keep configuration outside the image, and assume nodes can disappear mid-request.

### Automate provision and promotion

Environments should be reproducible. Infrastructure and application promotion (dev → test → prod) should be scripted, reviewed, and auditable.

### Observe before you scale

Autoscaling without metrics is guessing. Define SLIs (latency, error rate, saturation, freshness) before tuning replicas or instance sizes.

### Multi-environment parity, not identical twins

Keep environments similar enough that production surprises are rare, but do not force production cost and blast radius into every sandbox.

### Cost is an architectural signal

Idle capacity, chatty APIs, and unbounded storage growth are design smells. Budget and quotas belong in the same conversation as throughput.

### Escape hatches without premature multi-cloud

Design portable *interfaces* (open protocols, clear data export) where lock-in would be existential. Do not build dual-cloud complexity by default.

## Anti-patterns

- Lift-and-shift VMs with no packaging, health checks, or deployment pipeline
- Shared “god” clusters with no tenancy or blast-radius thinking
- Secrets in images, tickets, or chat
- Treating serverless / containers / Kubernetes as goals instead of tools

## Related

- [Architecture principles](architecture-principles.md)
- Patterns under `patterns/` as they are added (deployment, messaging, data access)
