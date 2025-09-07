
# Security Policy

## Reporting
Report vulnerabilities privately via GitHub Security Advisories or email.

## Secrets
- Never commit `.env` or credentials.
- Store runtime secrets in GitHub **Actions → Secrets and variables → Actions**.
- If a client-side feature needs a secret, proxy via a tiny backend; do not expose keys in the browser.

## Scanning
- Enable GitHub Advanced Security / secret scanning (if available).
- Dependabot alerts are enabled via `.github/dependabot.yml`.
