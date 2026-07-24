Security Policy

This is a personal learning/portfolio project — a GitOps home lab — and is not affiliated with any employer. It contains no production systems, no real user data, and no live credentials.

Reporting

If you spot a security issue (a leaked secret, a dangerous misconfiguration, a vulnerable dependency), please open a private report via GitHub → Security → Report a vulnerability on this repository, or open a regular issue if it isn't sensitive.

If a credential is ever found in this repository's history, assume it has already been rotated — but report it anyway.

Practices used here
Secret scanning + push protection enabled; gitleaks runs locally (pre-commit) and in CI over full history
Terraform scanned for misconfigurations (Trivy) on every PR
CI runs with a read-only token; all actions pinned to commit SHAs
No service-account key files; cloud auth is short-lived user credentials