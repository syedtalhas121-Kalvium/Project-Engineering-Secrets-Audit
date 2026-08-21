# EnvLeakApp — Secrets Audit Remediation

EnvLeakApp is a small Express service used to demonstrate secure handling of environment configuration. The repository history was rewritten to remove a previously committed `.env` file, and the incident details are recorded in [`SECRETS_AUDIT.md`](./SECRETS_AUDIT.md).

## Setup

1. Install dependencies with `npm install`.
2. Copy `.env.example` to `.env` and replace the placeholders with local values when running against a real database.
3. Start the service with `npm start`.
4. Verify the health endpoint at `http://localhost:3000/health`.

Never commit `.env` or any other local environment file. The committed `.env.example` contains placeholders only.

## Pre-commit protection

The repository includes a version-controlled hook at `.githooks/pre-commit`. Enable it locally with:

```bash
git config core.hooksPath .githooks
```

The hook blocks staged environment files and credential-shaped database connection strings.

## Security verification

Run the following from the repository root. The first command must produce no output, and the second must fail because `.env` no longer exists in the rewritten history:

```bash
git log --all --full-history -S "DATABASE_URL" -- .env
git show <old-leak-commit>:.env
```
