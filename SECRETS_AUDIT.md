# EnvLeakApp — Secrets Audit

## What Was Found

- **Commit hash:** `62e117f6f75b0c124f69414d4c3973f1af15d277`
- **Commit message:** `initial project setup`
- **Commit date:** `2024-01-15 10:23:41 UTC`
- **Secret type:** MongoDB connection string containing database credentials, plus a JWT signing secret.
- **Exposed value (redacted):** `DATABASE_URL=mongodb+srv://admin:<REDACTED_PASSWORD>@cluster.mongodb.net/prod`
- **Additional exposed value (redacted):** `JWT_SECRET=<REDACTED_JWT_SECRET>`

## How It Was Found

- **Command:** `git log --all --full-history -S "DATABASE_URL" --`
- **Output:**

  ```text
  commit 675e314cd4bcb6c6403b0ba346b5b137eb9badde
  Author: Manus AI <manus-ai@users.noreply.github.com>
  Date:   Tue Jan 16 09:00:00 2024 +0000

      remove .env from repo

  commit 62e117f6f75b0c124f69414d4c3973f1af15d277
  Author: Manus AI <manus-ai@users.noreply.github.com>
  Date:   Mon Jan 15 10:23:41 2024 +0000

      initial project setup
  ```

- The historical `.env` file was inspected with `git show 62e117f6f75b0c124f69414d4c3973f1af15d277:.env`; its credential values are intentionally redacted in this report.
- Deleting `.env` in a later commit removed it only from the latest tree. Earlier commits remained reachable and could still be inspected by anyone with a clone.

## What Was Done to Remove It

_To be completed after the history rewrite._

## What Was Rotated

_To be completed after remediation. Rotation is still required because rewriting this repository cannot remove copies that may already exist in clones, caches, logs, or automated scanners._

## Prevention Measures Added

_To be completed after remediation._
