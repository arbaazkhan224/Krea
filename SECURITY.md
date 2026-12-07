# Security Policy

## Reporting a vulnerability

Please do not disclose security vulnerabilities in public issues. Contact the repository maintainer privately through the contact details on the GitHub profile. Include a description, reproduction steps, impact, and supporting evidence with sensitive data removed.

## Secrets and private data

Never commit:
- .env or other environment files containing values
- Supabase service-role keys or database passwords
- Telegram bot tokens
- Firebase service-account JSON or private keys
- API tokens, passwords, or signing secrets
- Private student or user information

If a credential has been exposed, revoke or rotate it immediately. Deleting it from the latest commit does not remove it from Git history or make it safe again.
