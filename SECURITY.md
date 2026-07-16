# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in any repository of this ecosystem, **please do not open a public issue.**

Instead, email **[ericksonlopezf@gmail.com](mailto:ericksonlopezf@gmail.com)** with:

1. **Description** of the vulnerability
2. **Steps to reproduce** (or a proof-of-concept)
3. **Impact assessment** — what an attacker could achieve
4. **Suggested fix** (optional)

### What to expect

- **Acknowledgement** within 48 hours
- **Resolution target** within 14 days for critical issues
- Credit in the release notes (unless you prefer to remain anonymous)

## Scope

This handbook contains documentation only. For code vulnerabilities, report to the specific repository:

| Repository | Security scope |
|---|---|
| [`dotnet-enterprise-api`](https://github.com/ericksonlopezf/dotnet-enterprise-api) | JWT auth, API endpoints, database access |
| [`dotnet-shared-kernel`](https://github.com/ericksonlopezf/dotnet-shared-kernel) | NuGet package — domain abstractions |
| [`dapper-extensions-pg`](https://github.com/ericksonlopezf/dapper-extensions-pg) | NuGet package — PostgreSQL extensions |
| [`angular-enterprise-app`](https://github.com/ericksonlopezf/angular-enterprise-app) | Frontend SPA — auth flow, token handling |
