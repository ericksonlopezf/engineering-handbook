# Contributing to Engineering Handbook

Thank you for your interest in contributing! This document provides guidelines for contributing to this project.

## Getting Started

1. **Fork** the repository
2. **Clone** your fork locally
3. Create a **feature branch** from `develop`: `git checkout -b feature/your-feature develop`
4. Make your changes
5. **Commit** with a clear message
6. **Push** to your fork and create a **Pull Request** against `develop`

## Writing Standards

### ADRs (Architecture Decision Records)

1. Copy [`adrs/ADR-000-template.md`](adrs/ADR-000-template.md) to `adrs/ADR-NNN-short-title.md`
2. Fill in **Context**, **Decision**, **Consequences**, **Alternatives Considered**
3. Add a row to the ADR table in `README.md`
4. **Link to the implementation files** in the relevant repositories

**Format requirements:**
- Status: `Proposed` → `Accepted` → `Deprecated` / `Superseded by ADR-NNN`
- Date: ISO 8601 (`YYYY-MM-DD`)
- Every decision must link to the code that implements it

### Principles

- Write in clear, concise language
- Include code examples from the actual ecosystem repositories
- Link to relevant ADRs

### Runbooks

- Step-by-step instructions, validated against real environments
- Include prerequisites and troubleshooting sections
- Use code blocks for all commands

## Markdown Standards

- All markdown must pass [markdownlint](https://github.com/DavidAnson/markdownlint) (enforced in CI)
- Use ATX-style headings (`#`, `##`, etc.)
- One sentence per line for better diffs
- Use fenced code blocks with language identifiers

## Pull Request Guidelines

- **One concern per PR** — keep changes focused
- **Update CHANGELOG.md** — add your changes under `[Unreleased]`
- **Ensure CI passes** — markdown lint must pass
- **Ground in code** — every document should reference real implementations

## What to Contribute

- 📖 New ADRs for decisions made in the ecosystem
- 📖 Principle documents explaining architectural patterns
- 📖 Runbooks for operational procedures
- 📖 Glossary entries for domain-specific terms
- 🐛 Fixes for broken links or outdated references

## What NOT to Contribute

- ❌ Generic advice not grounded in the ecosystem's code
- ❌ ADRs for decisions not yet implemented

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
