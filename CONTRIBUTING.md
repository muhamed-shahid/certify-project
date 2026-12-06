# Contributing to Certify

Thanks for your interest in improving Certify. Contributions such as bug reports, suggestions, and pull requests are welcome.

## Getting Set Up

Follow the [Getting Started](README.md#getting-started) section of the README to run the client and server locally.

## Reporting Bugs and Requesting Features

Open an issue using the **Bug report** or **Feature request** template. Include enough detail for someone else to reproduce the problem or understand the idea.

## Submitting a Pull Request

1. Fork the repository and create a branch from `main`:
   ```bash
   git checkout -b feature/short-description
   ```
2. Keep the change focused on one fix or feature.
3. Follow the existing code style. The repository's `.editorconfig` defines basic formatting.
4. In `client/`, make sure these pass:
   ```bash
   npm run lint
   npm run build
   ```
5. Test your change manually against a running server.
6. Write clear commit messages, for example `Fix certificate verification error message`.
7. Open a pull request and fill in the template.

## Security Issues

Please do not report security vulnerabilities in public issues. See [SECURITY.md](SECURITY.md).
