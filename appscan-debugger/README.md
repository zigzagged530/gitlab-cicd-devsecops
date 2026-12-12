# Module `appscan-debugger` — HCL AppScan on Cloud debugger for GitLab CI/CD

AI agent instructions (`AGENT.md`) for diagnosing HCL AppScan on Cloud (ASoC) scans that run from a Linux Docker image inside GitLab CI/CD pipelines.

- **Main use case**: scans that exit with code 0 and a valid-looking IRX file while most of the source code was silently skipped (missing .NET SDK, C/C++ toolchain or JDK in the image).
- **Method**: identify language and scan mode, compare file counts per scanner phase, read IFA 2.0 output, check SDK presence, compare with a reference scan, then validate the workaround.
- **Inputs**: pipeline logs, scan mode, Docker image details. Never paste tokens or API keys.

Usage: load `AGENT.md` as the agent's system prompt or first message, then describe the problem or paste the scan logs.

Licence: [MIT](../LICENSE) © 2026 zigzagged530
