# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in Runside (desktop app, companion daemon/CLI, mobile app, web app, or relay API), please report it privately rather than opening a public GitHub issue.

- **Email:** [security@runside.dev](mailto:security@runside.dev)
- **Expected initial response:** Within 48 hours

Please include:
- A clear description of the vulnerability and potential impact
- Steps to reproduce or a minimal proof of concept
- Affected Runside version(s) and operating system(s)

## Security Principles

Runside is built with a privacy-first, least-privilege model:

- **Zero-account direct pairing:** Local LAN and Tailscale/VPN pairing works without creating a cloud account.
- **No arbitrary shell execution:** Remote actions are restricted to explicitly enabled, Ed25519-signed Safe Actions.
- **End-to-end encrypted relay:** Optional Cloud Relay connections encrypt payloads between your paired devices.

We appreciate responsible disclosure and will coordinate fixes and advisories promptly.
