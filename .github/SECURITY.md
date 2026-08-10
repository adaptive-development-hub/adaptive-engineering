# Security

## Reporting a vulnerability

If you discover a security issue in this repository (for example, accidentally committed secrets, unsafe example defaults, or documentation that encourages insecure practice), please report it privately.

**Do not open a public issue for secrets or exploitable material.**

Email: **security@adaptivedev.in**

Include:

- Description of the issue
- Affected files or paths
- Steps to reproduce (if applicable)
- Whether any credentials or personal data appear to be exposed

We will acknowledge receipt and work on a fix. Rotate any exposed credentials immediately on your side if you believe they were live.

## Handbook expectations

- Never commit API keys, tokens, certificates, or production connection strings.
- Examples must use clearly fake credentials and local-only defaults.
- Prefer documenting secure defaults (least privilege, redaction, tenant isolation) over insecure shortcuts “for demo purposes.”
