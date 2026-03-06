# max-badge

## Project / Meta

[![Stars](https://img.shields.io/github/stars/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge/stargazers)
[![Forks](https://img.shields.io/github/forks/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge/network/members)
[![Watchers](https://img.shields.io/github/watchers/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge/watchers)
[![Issues](https://img.shields.io/github/issues/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge/issues)
[![Pull Requests](https://img.shields.io/github/issues-pr/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge/pulls)
[![Last Commit](https://img.shields.io/github/last-commit/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge/commits/main)
[![Commit Activity](https://img.shields.io/github/commit-activity/m/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge/graphs/commit-activity)
[![Contributors](https://img.shields.io/github/contributors/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge/graphs/contributors)
[![Repo Size](https://img.shields.io/github/repo-size/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge)
[![Language Count](https://img.shields.io/github/languages/count/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge)
[![Top Language](https://img.shields.io/github/languages/top/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge)
[![Release](https://img.shields.io/github/v/release/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge/releases)
[![Tag](https://img.shields.io/github/v/tag/pancakesaregood/max-badge?style=for-the-badge)](https://github.com/pancakesaregood/max-badge/tags)

## Build / Quality / Security

[![CI](https://img.shields.io/github/actions/workflow/status/pancakesaregood/max-badge/ci.yml?branch=main&style=for-the-badge&label=CI)](https://github.com/pancakesaregood/max-badge/actions/workflows/ci.yml)
[![Lint](https://img.shields.io/github/actions/workflow/status/pancakesaregood/max-badge/lint.yml?branch=main&style=for-the-badge&label=Lint)](https://github.com/pancakesaregood/max-badge/actions/workflows/lint.yml)
[![CodeQL](https://img.shields.io/github/actions/workflow/status/pancakesaregood/max-badge/codeql.yml?branch=main&style=for-the-badge&label=CodeQL)](https://github.com/pancakesaregood/max-badge/actions/workflows/codeql.yml)
[![Dependabot Enabled](https://img.shields.io/badge/dependabot-enabled-2ea44f?style=for-the-badge&logo=dependabot)](.github/dependabot.yml)

## Community / License

[![License](https://img.shields.io/github/license/pancakesaregood/max-badge?style=for-the-badge)](LICENSE)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-2ea44f?style=for-the-badge)](CONTRIBUTING.md)
[![Code of Conduct](https://img.shields.io/badge/code_of_conduct-present-2ea44f?style=for-the-badge)](CODE_OF_CONDUCT.md)
[![Security Policy](https://img.shields.io/badge/security-policy-present-2ea44f?style=for-the-badge)](SECURITY.md)

## Overview

This repository is a lightweight, GitHub-native project health baseline. It focuses on real, defensible repository signals: automation, linting, security scanning, dependency maintenance, and contributor policy files.

## Status

- CI, lint, and CodeQL workflows run from `.github/workflows/`.
- Dependabot is configured for GitHub Actions updates.
- Release and tag badges are wired to the repository and will turn active once releases/tags exist.
- Versioning follows Semantic Versioning and changes are tracked in `CHANGELOG.md`.
- Coverage badges are intentionally omitted until a real test suite and reporting pipeline exist.

## Development

1. Clone the repository.
2. Create a feature branch from `main`.
3. Make focused changes and update docs or policies as needed.
4. Open a pull request and let CI, lint, and CodeQL validate the change.

Optional local markdown lint:

```bash
npx markdownlint-cli2 "**/*.md"
```

## Security

See [SECURITY.md](SECURITY.md) for vulnerability reporting and support scope.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution workflow and pull request expectations.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
