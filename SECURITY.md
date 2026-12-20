# Security Policy

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Use GitHub's private vulnerability reporting for this repository if enabled: open the **Security** tab and choose **Report a vulnerability**. If private reporting is unavailable, reach out privately to the repository maintainer listed on GitHub.

When reporting, include:

- A clear description of the issue and affected module or CLI command (`session-log`, `token_saver/`, etc.).
- Minimal reproduction steps using synthetic data (never real tokens, keys, or private repository contents).
- Potential impact (e.g., unintended file read/write, path traversal, or secret leakage into session logs).
- Any suggested fix or mitigation.

## Supported Versions

Security fixes are applied on the latest `main` branch.

## Data Handling Notes

- TokenSaver processes local source files and session notes (`.session.log`). Do not record API keys, passwords, tokens, or credentials into session ledgers.
- Review exported ledger prompts before pasting them into external LLM services.
