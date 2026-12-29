# Local Development Setup

This runbook gets the full `dotnet-enterprise-api` + `angular-enterprise-app` + `postgresql-lab` stack running locally from scratch.

**Estimated time:** 15–20 minutes (first run)

---

## Prerequisites

| Tool | Version | Verify |
|---|---|---|
| .NET SDK | 10.0+ | `dotnet --version` |
| Node.js | 22+ | `node --version` |
| Docker Desktop | Latest | `docker --version` |
| Git | 2.40+ | `git --version` |

---

## Step 1: Clone repositories

```bash
# Clone all repos into a common parent directory
mkdir myGithub && cd myGithub

git clone https://github.com/ericksonlopezf/dotnet-result
git clone https://github.com/ericksonlopezf/dotnet-shared-kernel
git clone https://github.com/ericksonlopezf/dotnet-dapper-extensions
git clone https://github.com/ericksonlopezf/dotnet-enterprise-api
git clone https://github.com/ericksonlopezf/angular-enterprise-app
git clone https://github.com/ericksonlopezf/postgresql-lab
```

---

## Step 2: Start PostgreSQL

```bash
cd postgresql-lab
docker compose -f docker/docker-compose.yml up -d

# Wait for healthy status
docker compose -f docker/docker-compose.yml ps

# Verify connection
psql "postgresql://pglab:pglab@localhost:5433/pglab" -c "SELECT version();"
```

The Enterprise API uses a **separate database** from the lab. Create it:

```bash
psql "postgresql://pglab:pglab@localhost:5433/" \
  -c "CREATE DATABASE enterprise_api OWNER pglab;"
```

---

## Step 3: Configure `dotnet-enterprise-api`

```bash
cd dotnet-enterprise-api
```

Create `src/EnterpriseApi.Api/appsettings.Development.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5433;Database=enterprise_api;Username=pglab;Password=pglab"
  },
  "Jwt": {
    "SecretKey": "development-secret-key-minimum-32-characters!!",
    "Issuer": "EnterpriseApi",
    "Audience": "EnterpriseApi.Client",
    "ExpiresMinutes": "60"
  },
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft.AspNetCore": "Warning"
      }
    }
  }
}
```

> **Note:** `appsettings.Development.json` is in `.gitignore`. Never commit secrets.

---

## Step 4: Build and restore NuGet packages

The Enterprise API depends on local NuGet packages. Pack them first:

```bash
# Pack dotnet-result
cd ../dotnet-result
dotnet pack --configuration Release -o ./nupkg

# Pack dotnet-shared-kernel
cd ../dotnet-shared-kernel
dotnet pack --configuration Release -o ./nupkg

# Pack dotnet-dapper-extensions
cd ../dotnet-dapper-extensions
dotnet pack --configuration Release -o ./nupkg

# Restore enterprise-api (it looks for packages in local folders)
cd ../dotnet-enterprise-api
dotnet restore
dotnet build
```

> If packages are not found, configure a local NuGet source:
> ```bash
> dotnet nuget add source ~/myGithub/dotnet-dapper-extensions/nupkg --name local-dapper
> ```

---

## Step 5: Run the API

```bash
cd dotnet-enterprise-api
dotnet run --project src/EnterpriseApi.Api
```

Verify:
- **Swagger UI:** http://localhost:5000/swagger
- **Health:** http://localhost:5000/health (if configured)

Expected output:
```
[Information] Application starting...
[Information] Listening on http://localhost:5000
```

---

## Step 6: Run the Angular app

```bash
cd ../angular-enterprise-app
npm install
npm start
```

- **App:** http://localhost:4200
- **API target:** http://localhost:5000 (configured in `environment.ts`)

---

## Step 7: Run the lab (optional)

```bash
cd ../postgresql-lab

# Seed lab data (takes ~2 minutes for 2.2M rows)
psql "postgresql://pglab:pglab@localhost:5433/pglab" -f scripts/init.sql

# Run a lab
psql "postgresql://pglab:pglab@localhost:5433/pglab" -f 05-pagination/experiments.sql
```

---

## Step 8: Run tests

```bash
# Unit tests (no Docker required)
cd dotnet-enterprise-api
dotnet test tests/EnterpriseApi.Tests.Unit

# Integration tests (requires Docker — Testcontainers spins up PostgreSQL)
dotnet test tests/EnterpriseApi.Tests.Integration

# dotnet-dapper-extensions tests
cd ../dotnet-dapper-extensions
dotnet test
```

---

## Troubleshooting

### Port conflicts

| Service | Port | Kill command |
|---|---|---|
| PostgreSQL (lab) | 5433 | `docker stop pglab` |
| .NET API | 5000 | `Ctrl+C` in terminal |
| Angular | 4200 | `Ctrl+C` in terminal |
| pgAdmin | 5050 | `docker stop pglab-admin` |

### NuGet package not found

```bash
# List configured sources
dotnet nuget list source

# Add local source for current session
dotnet nuget add source /path/to/nupkg --name local
```

### `TreatWarningsAsErrors` blocks build

All repos use `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`. Fix all compiler warnings before committing.

### Angular build: `@angular/animations` deprecation

Angular 22 deprecated `@angular/animations`. The app uses CSS-only animations. Do not add `provideAnimations()` to `app.config.ts`.

---

## Environment Variables Reference

| Variable | Service | Description |
|---|---|---|
| `ConnectionStrings__DefaultConnection` | API | PostgreSQL connection string |
| `Jwt__SecretKey` | API | HMAC-SHA256 signing key (min 32 chars) |
| `ASPNETCORE_ENVIRONMENT` | API | `Development` / `Production` |
