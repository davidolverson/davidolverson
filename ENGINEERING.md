# Engineering walkthrough

[Profile](./README.md) · [Interactive API examples](https://www.moderngrindtech.com/demos/api) · [Contact](mailto:david@moderngrindtech.com)

These are public engineering samples. Each link below opens the source revision used for the focused test run.

## 1. Keep scheduled work from running twice

A second timer tick can arrive while a job is still running. The [VIBE CRM runner](https://github.com/davidolverson/vibe-crm-template/blob/538569f5470e6267651c9399365f2ca3b769c4a9/scripts/cron-runner.mjs) checks for an in-flight job and repeat dispatch within the same minute. [Three tests](https://github.com/davidolverson/vibe-crm-template/blob/538569f5470e6267651c9399365f2ca3b769c4a9/scripts/cron-runner.test.mjs) exercise timing, dispatch and configuration with a mock transport.

**Boundary** — This guard operates within a runner process. For multiple workers I would add a durable job key and enforce uniqueness at the database boundary.

Run from the VIBE repository root with Node.js.

```sh
node --test scripts/cron-runner.test.mjs
```

## 2. Make invoices and credits agree

Rounding a positive half-cent up and a negative half-cent toward zero can leave a balance after a reversal. The [invoice math](https://github.com/davidolverson/remodeling-contractor-site/blob/78339553b136ed386f511139a2a749028fadb700/lib/invoicing/money.ts) uses integer cents and rounds ties away from zero. The [38 tests](https://github.com/davidolverson/remodeling-contractor-site/blob/78339553b136ed386f511139a2a749028fadb700/tests/invoicing/money.test.ts) include negative adjustments, fractional input and invalid amounts.

**Boundary** — These tests cover calculations. Reconciling actual processor settlements requires separate integration tests.

## 3. Protect migration history

Changing an old SQL file can leave two installations with different schemas even if they report the same migration version. The [consulting platform checks](https://github.com/davidolverson/owners-rep-consulting-platform/blob/303a6d0ae2423673c2be92e57f855bac39107d8c/tests/migration-integrity.test.ts) compare migration files with their recorded history. The 24 checks include 19 SQL files.

**Boundary** — File checks cannot establish whether a migration will lock a large table or complete within a production maintenance window.

## Verification record

On January 2, 2027, **65 focused tests passed** in an isolated local run. The run used Node.js 24.24.0, Vitest 4.1.6 for invoicing, and Vitest 4.1.11 with Zod 4.4.3 for migration checks. The Vitest suites used the versions pinned in the respective lockfiles. This run covered selected sources only. It did not include full builds, browser tests, CI, live payment services or a running database.

## More code to inspect

- [Brokerage OS listing sync](https://github.com/davidolverson/brokerage-os/blob/main/src/lib/mls/sync-engine.ts) — Follow a listing update through the database and photo replacement.
- [Course platform](https://github.com/davidolverson/brokerage-recruiting-course-platform/blob/main/src/lib/db/course.ts) — Review how lesson progress and quiz attempts are stored.
- [AI-assisted review checklist](https://github.com/davidolverson/claude-code-verification-skill) — A prompt-based checklist for inspecting changes and test output. Enforcement belongs in automated checks and code review.
