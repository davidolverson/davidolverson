# Engineering walkthrough

[Profile](./README.md) · [Interactive API examples](https://www.moderngrindtech.com/demos/api) · [Contact](mailto:david@moderngrindtech.com)

The three examples below link to the exact source revisions I tested. Run each command from the root of its repository. For the two Vitest suites, install dependencies with `npm ci` first.

## 1. Keep scheduled work from running twice

A second timer tick can arrive while a job is still running. The [VIBE CRM runner](https://github.com/davidolverson/vibe-crm-template/blob/538569f5470e6267651c9399365f2ca3b769c4a9/scripts/cron-runner.mjs) checks for an in-flight job and repeat dispatch within the same minute. [Three tests](https://github.com/davidolverson/vibe-crm-template/blob/538569f5470e6267651c9399365f2ca3b769c4a9/scripts/cron-runner.test.mjs) exercise timing, dispatch and configuration with a mock transport.

**Limit.** This guard operates within a runner process. For multiple workers I would add a durable job key and enforce uniqueness at the database boundary.

This test runs directly in Node.js.

```sh
node --test scripts/cron-runner.test.mjs
```

## 2. Make invoices and credits agree

Rounding a positive half-cent up and a negative half-cent toward zero can leave a balance after a reversal. The [invoice math](https://github.com/davidolverson/remodeling-contractor-site/blob/78339553b136ed386f511139a2a749028fadb700/lib/invoicing/money.ts) uses integer cents and rounds ties away from zero. The [38 tests](https://github.com/davidolverson/remodeling-contractor-site/blob/78339553b136ed386f511139a2a749028fadb700/tests/invoicing/money.test.ts) include negative adjustments, fractional input and invalid amounts.

**Limit.** These tests cover calculations. Reconciling actual processor settlements requires separate integration tests.

```sh
npm test -- tests/invoicing/money.test.ts
```

## 3. Check database migrations

A missing SQL file can break a fresh installation even when an existing deployment looks healthy. The [consulting platform checks](https://github.com/davidolverson/owners-rep-consulting-platform/blob/303a6d0ae2423673c2be92e57f855bac39107d8c/tests/migration-integrity.test.ts) cover the journal and snapshot chain for 19 migrations. The 24 tests also check that the application and database agree on permitted status values and that selected SQL safeguards remain in place.

**Limit.** These checks can miss arbitrary edits to an existing SQL file. Testing lock times requires running the migrations against a representative database.

```sh
npm test -- tests/migration-integrity.test.ts
```

## Verification record

On January 2, 2027, **65 focused tests passed** in an isolated local run. The run used Node.js 24.24.0, Vitest 4.1.6 for invoicing, and Vitest 4.1.11 with Zod 4.4.3 for migration checks. The Vitest suites used the versions pinned in the respective lockfiles. This run covered selected sources only. It did not include full builds, browser tests, CI, live payment services or a running database.

## Follow-up fix for ambiguous invoice amounts

Typing `1,25` used to show $125 in the invoice calculator. The parser discarded commas before checking the number. It now validates thousands separators first, keeps `$1,234.50` valid and rejects ambiguous amounts so the user can correct them.

The same parser appears in the [contractor template](https://github.com/davidolverson/remodeling-contractor-site/commit/572876317dff14353f63b88d6efc1b67a4bc1046) and the [consulting template](https://github.com/davidolverson/owners-rep-consulting-platform/commit/3b5c3fcd1ce56a729ce58d61e4ebf7431735d935). Three new tests cover misplaced commas, spaces between digits and repeated signs or currency symbols. The expanded invoice suite passed all 41 tests in each template in isolation. Run the invoice command above in either repository.

## More code to inspect

These links follow the current project branches.

- [Brokerage OS listing sync](https://github.com/davidolverson/brokerage-os/blob/main/src/lib/mls/sync-engine.ts). Follow a listing update through the database and photo replacement.
- [Course platform](https://github.com/davidolverson/brokerage-recruiting-course-platform/blob/main/src/lib/db/course.ts). Review how lesson progress and quiz attempts are stored. For billing, compare the [Stripe webhook handler](https://github.com/davidolverson/brokerage-recruiting-course-platform/blob/main/src/app/api/billing/webhook/route.ts) with its [event mapping tests](https://github.com/davidolverson/brokerage-recruiting-course-platform/blob/main/src/app/api/billing/webhook/webhook-effect.test.ts).
- [AI-assisted review checklist](https://github.com/davidolverson/claude-code-verification-skill). A prompt-based checklist for inspecting changes and test output. Enforcement belongs in automated checks and code review.

