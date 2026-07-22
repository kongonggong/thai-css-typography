# Security Policy

## Supported versions

This project is documentation and agent instructions rather than a versioned application. Security-related corrections are applied to the latest content on the `main` branch.

## Reporting a vulnerability

Do not open a public issue for a vulnerability that could expose credentials, modify files outside the requested scope, enable unsafe command execution, or otherwise put users at risk.

Use [GitHub private vulnerability reporting](https://github.com/kongonggong/thai-css-typography/security/advisories/new) when available. If that option is unavailable, contact the maintainer through the [GitHub profile](https://github.com/kongonggong) and request a private channel without disclosing sensitive details publicly.

Include, when possible:

- The affected file and commit.
- A clear description of the impact.
- Minimal reproduction steps.
- Any suggested mitigation.

The maintainer will review reports on a best-effort basis, coordinate a fix, and credit reporters unless they prefer to remain anonymous.

## Security model

- The repository contains Markdown instructions and does not collect telemetry or credentials.
- Installation commands download files from this GitHub repository.
- Installed skills operate with the permissions granted to the host coding agent.
- The Thai typography fix workflow must audit first and receive explicit user approval before changing files.

Potentially unsafe behavior—such as editing before approval, touching unrelated files, escaping the requested path, or running undocumented commands—should be reported as a security issue.
