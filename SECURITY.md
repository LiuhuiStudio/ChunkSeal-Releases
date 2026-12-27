# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability, signature bypass, license-handling flaw, or privacy issue in **ChunkSeal** or **ChunkSeal Forensics**, please **do not open a public GitHub Issue**.

Send a private report to:

- **Email**: `support@mrgratitudemc.com`
- **Subject**: `[SECURITY] ChunkSeal — <brief summary>`

Please include:
- Affected component and version (plugin edition or desktop/CLI build)
- Server software & version (e.g., Paper / Folia 1.21.x) and Java version
- Steps to reproduce or a minimal proof of concept
- Potential impact and any suggested mitigation

We will review reports promptly and coordinate disclosure once a fix is ready.

## Do Not Post Sensitive Files in Public Issues

For your own security and your players' privacy, **NEVER** attach or paste any of the following in public GitHub Issues, discussions, or comments:

- `master.key`
- `forensics_ed25519.key`
- `license.dat` (or any `studio.lic` / offline license content)
- Unredacted `antisteal.db` SQLite databases
- Raw player IP addresses, UUIDs tied to private personal info, or unredacted server logs

If troubleshooting requires sharing sensitive diagnostics, open a private ticket on [Discord](https://discord.gg/kjgAytxygB) or email `support@mrgratitudemc.com`.

## Package Integrity

Always verify downloaded release binaries against the published SHA-256 manifest before execution. Never disable antivirus software. If a checksum does not match, stop immediately and notify `support@mrgratitudemc.com`.
