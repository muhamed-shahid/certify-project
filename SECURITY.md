# Security Policy

## Reporting a Vulnerability

If you find a security vulnerability in this project, please **do not open a public issue**.

Report it privately instead, using one of these options:

- GitHub's [private vulnerability reporting](https://github.com/muhamed-shahid/certify-project/security/advisories/new), if it is enabled for this repository
- Contacting the maintainer, [@muhamed-shahid](https://github.com/muhamed-shahid), directly through GitHub

Please include:

- A description of the issue and its potential impact
- Steps to reproduce it
- Any suggested fix, if you have one

You will receive an acknowledgement as soon as possible. Please allow reasonable time for a fix before disclosing the issue publicly.

## Supported Versions

Only the latest code on the `main` branch is supported with security fixes.

## Handling Secrets

- Never commit `.env` files or real credentials. Use the provided `.env.example` files as templates.
- If a secret is accidentally committed, rotate it immediately. Removing it from the code is not enough, because it remains in Git history.
