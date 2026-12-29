# Contributing to Engineering Handbook

Thank you for your interest in contributing! This document provides guidelines for contributing to this project.

## Getting Started

1. **Fork** the repository
2. **Clone** your fork locally
3. Create a **feature branch** from `main`: `git checkout -b feature/your-feature main`
4. Make your changes
5. **Commit** with a clear message
6. **Push** to your fork and create a **Pull Request** against `main`

## Writing Standards

### ADRs (Architecture Decision Records)

1. Copy [`adrs/HB-ADR-000-template.md`](adrs/HB-ADR-000-template.md) to `adrs/HB-ADR-NNN-short-title.md` (using the `HB-ADR-NNN` prefix per `ADR-043`)
2. Fill in **Status**, **Context**, **Decision**, **Alternatives Considered**, and **Consequences**
3. Update `README.md` and `CHANGELOG.md` (`[Unreleased]`) when adding a new ADR
4. **Link to the implementation files** in the relevant public repositories (never reference excluded/commercial internal repositories)

**Format requirements:**
- Status: `Proposed` → `Accepted` → `Deprecated` / `Superseded by HB-ADR-NNN` (or canonical `ADR-NNN`)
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
- Write 100% of prose, comments, and code snippets in technical English
- Use pure ASCII `Erickson Lopez` for author/maintainer identity
- Use ATX-style headings (`#`, `##`, etc.) with a single top-level `#` H1 per document
- Validate Mermaid diagrams (`&lt;T&gt;` in flowcharts, `~T~` in class diagrams) and case-sensitive relative links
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

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE), and that you will abide by our [Code of Conduct](CODE_OF_CONDUCT.md). See [SUPPORT.md](SUPPORT.md) for maintainer contact channels.
