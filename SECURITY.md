# Security and responsible disclosure

## Secrets and repository hygiene

Do not commit `.env` files, OAuth credentials, database URLs with passwords, session secrets, Forge API keys, or exported user data. The repository includes `docs/environment.template` only as a list of variable names. Use your hosting provider’s encrypted secret manager for real values.

Before pushing, review the staged diff and run the secret-search command in `docs/DEPLOYMENT.md`. Generated folders such as `node_modules`, `dist`, `.manus-logs`, `.git`, Python `__pycache__` folders, and Manus-local project metadata must stay outside the public repository.

## Reporting a vulnerability

Do not open a public issue containing a reproducible exploit, secret, or user data. Instead, contact the repository maintainers through the private security contact listed in the repository’s GitHub Security tab, include affected version/commit, impact, reproduction steps, and a suggested remediation if available. Maintain a coordinated disclosure process and acknowledge reports after verifying the issue.

## Deployment safeguards

Use HTTPS in production, generate a long random `JWT_SECRET`, restrict database access to the deployed service, and rotate credentials if they are exposed. Review OAuth redirect origins when deploying to a new host. The current project uses Manus-specific OAuth and Forge storage routes; external deployment requires equivalent secure configuration or a deliberate replacement of those integrations.
