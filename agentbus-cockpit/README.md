# AgentBus Cockpit · Preserve an unchanged empty turn list

[View the patch](./turnRows.patch) · [Upstream source at 696446c](https://github.com/StaysUp/agentbus-cockpit/blob/696446c1308f5372eed73aba3d7f389afa536e77/src/data/turnRows.ts#L24)

`keepRows` promises to return the previous array when a read contains no changes. Before the first turn arrives, two reads can each produce a fresh empty array. The early return was passing the second array through, breaking that promise.

```ts
const empty: Turn[] = []
keepRows(empty, []) === empty  // false before the fix, true after
```

The one-line change returns the original array when both lists are empty. The first real turn still passes through immediately. The three tests also cover a prepend that shifts existing turns and an edit to an earlier answer that leaves the final reply unchanged.

## Verification

| Check | Result |
| --- | --- |
| Three tests in the patch, isolated Vitest 4.1.11 | One failed before the change. All three passed afterward. |
| Independent comparison of 36 pairs of turn lists | All passed, including reference identity and input preservation. |
| Separate local check with `buildTurns` and synthetic current and legacy events | Failed on the original helper. Passed with the fix, including 16 assertions in each of Chromium and WebKit. |
| TypeScript 5.9.3 | No diagnostics in either changed file. |

Codex prepared the patch, wrote the tests and ran the checks. A separate Codex review verified that the patch applies and reverses cleanly. These were isolated automated checks on extracted source. The full locked dependency suite, production build and recorded-session UI replay remain unverified.

## Apply and test

Save `turnRows.patch` one directory above a clean [Cockpit](https://github.com/StaysUp/agentbus-cockpit) checkout at `696446c1308f5372eed73aba3d7f389afa536e77`. From the repository root, run

```sh
git apply --check --whitespace=error-all ../turnRows.patch
git apply ../turnRows.patch
npm ci
npm test
npm run build
```

Upstream code © 2026 Dmitrii Branitskii. [FSL-1.1-ALv2](https://github.com/StaysUp/agentbus-cockpit/blob/696446c1308f5372eed73aba3d7f389afa536e77/LICENSE).
