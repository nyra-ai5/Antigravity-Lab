# Security Policy

## Scope

Antigravity Lab is a public sandbox for evaluating AI coding agents. It is not a production application and must not contain confidential information.

## Do not add

- API keys, access tokens, passwords, cookies, SSH/private keys, or certificates.
- Real environment files such as `.env`.
- Customer records, private messages, personal identifiers, or production database exports.
- Links or scripts that silently download and execute remote code.

## Safe testing

- Review files before running them.
- Use disposable test accounts and synthetic data only.
- Keep network access and external integrations disabled unless a specific test requires them and the user approves.
- Review every proposed diff before accepting it.
- Do not connect this repository to production deployments or privileged automation.

## If sensitive data is exposed

Do not copy the value into an issue or chat. Revoke or rotate the credential immediately, then remove the exposed data from the repository and its history as appropriate.
