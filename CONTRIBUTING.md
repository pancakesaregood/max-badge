# Contributing

Thanks for contributing.

## Workflow

1. Fork the repository and create a branch from `main`.
2. Keep changes focused and include docs updates when behavior or policy changes.
3. Open a pull request that explains what changed, why it changed, and how it was validated.

## Quality Gates

Pull requests are expected to pass:

- CI workflow (`.github/workflows/ci.yml`)
- Lint workflow (`.github/workflows/lint.yml`)
- CodeQL workflow (`.github/workflows/codeql.yml`)

## Local Checks (Optional)

If you have Node.js installed, you can run markdown lint locally:

```bash
npx markdownlint-cli2 "**/*.md"
```
