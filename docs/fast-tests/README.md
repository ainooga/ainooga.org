# Fast tests: design and findings

## Test design

- **One browser journey.** The [poll spec](../../tests/e2e/polls.test.ts) uses Chromium, real cookies and native dialog behavior, the actual poll handler, and a separate ephemeral D1 database. Drop the response only after a vote commits; switch voters in a second tab; reject the stale retry; verify that Escape restores focus and keeps the draft; require explicit approval before writing the new voter's ballot. No production network or content build.
- **Verify other behavior where it lives.** Node and jsdom own parsing, command policies, mounted UI transitions and request/response contracts. For example, [newsletter recovery](../../tests/components/newsletter-recovery.test.ts) observes a lost `201`, a spent proof returning `400`, a fresh proof returning `200`, and one email. Separate [D1 tests](../../tests/integration/forms.test.ts) prove normalized claims and single-use redemption. This does not certify native email validation or live Turnstile timing.
- **Use D1 where SQL matters.** Keep real constraints, atomic batches, races, historical migrations and SQL clocks. Reuse local runtimes across cases in compatible files, but allocate a fresh, never-reused binding per case. Start the shared runtime in `beforeAll` with `bindingPool.warm()` so workerd cold start is charged to the hook budget, never to the first case's test timeout. Drain background work before releasing it. Prepare unchanged migration batches inside workerd. Run [capacity](../../tests/capacity/capacity.test.ts) separately in CI: it seeds 24,000 ballots locally to check storage and queries, not 24,000 HTTP requests.
- **Run independent lanes against the commit.** [Pre-commit](../../.githooks/pre-commit) finishes staged lint and image checks, then exports the index and runs Node/jsdom, D1 and Chromium in parallel. Unstaged files and generated content cannot make that snapshot pass. Use `pnpm test:local` for the same lanes against the working tree. Each lane passes its worker cap through `AINOOGA_VITEST_WORKERS`, because a CLI `--maxWorkers` is not inherited by projects that `extends: true`; the D1 lane takes all but one core, the fast lane half. [CI](../../.github/workflows/check.yml) also runs capacity and builds and checks the artifact once; the hook does neither. CI sets `AINOOGA_VERBOSE=1` for per-case durations and requests the `github-actions` reporter alongside it, since naming any reporter suppresses vitest's default set.

## Findings

| Measurement                                                    |                          Result |
| -------------------------------------------------------------- | ------------------------------: |
| Old application suite, sequential, 640 cases                   |                       100.096 s |
| Old poll browser command with content build                    |                        78.390 s |
| Same ten old browser cases without content build, clean source |                        14.117 s |
| Current hook, TypeScript edit, 30 passes                       |   16.728 s median, 17.640 s p95 |
| Current hook, mixed staged edits, 30 passes                    |   16.904 s median, 18.836 s p95 |
| Current hook, four-core affinity pilot                         |                        44.793 s |
| Current hook, one memory sample                                | 3.78 GiB peak PSS, 17.22 s wall |

The 30-run samples used Linux, Node 24.20.0, pnpm 11.7.0 and 15 available logical CPUs, with 631 local cases per run. The previous hook took about 1.6–1.7 s and did not run tests. The test suite passed on Node 22, including coverage thresholds, capacity and artifact smoke. Independent fault checks caught wrong-cookie retry, regenerated request IDs, nonmodal dialogs, missing focus restoration, duplicate claims and stale concurrent writes. Cancellation after the first accepted ballot closed the loopback listener and cleaned up the observed browser/runtime processes.

### Runner budgets

Three CI runs in 16 days failed with `Test timed out in 5000ms` in the `db` project (`231de43` push, `229df9e` schedule, `9243415` schedule). `members-preservation.test.ts:66` timed out in all three, so the failure was a budget, not a flake. Two causes, both measured:

- **Per-case runtime boot.** `memberFixture()` and `auth-cleanup` took the default `open = database`, which builds a new Miniflare runtime per call: 6 cases in `members-preservation`, 5 in `members-security`, 2 in `members`, 1 in `members-cli`, 5 in `auth-cleanup`. Each paid workerd cold start inside its own timeout. They now consume the shared `fileDatabase()` pool.
- **The printed worker cap was not the applied cap.** Projects that `extends: true` inherit the root `maxWorkers`, and the inherited value wins over `--maxWorkers`, so both lanes printed 2 and ran 4. On a 4-vCPU runner that put roughly nine CPU-hungry processes on four cores and stretched every case toward 5 s.

| Measurement                                                  |                                      Result |
| ------------------------------------------------------------ | ------------------------------------------: |
| db lane, CLI `--maxWorkers` 1 / 2 / 4                        |     29.6 / 27.6 / 30.1 s — flag ineffective |
| db lane, `AINOOGA_VITEST_WORKERS` 1 / 2 / 4                  |                        93.1 / 52.9 / 29.1 s |
| Cold start of one pooled runtime, then six migrations        |                        ~195 ms, then ~56 ms |
| db lane, 4-core affinity, before pooling members and cleanup |                                      36.0 s |
| db lane, 4-core affinity, after pooling                      |                                      27.5 s |
| All three lanes, 4-core affinity, db=2 / fast=2              |           48.6 s wall, slowest case 1774 ms |
| All three lanes, 4-core affinity, db=3 / fast=2              | 37.8-41.4 s wall, slowest case 1908-2140 ms |
| CI `test:local` with the db case budget lowered to 3000 ms   |                  pass, every case under 3 s |

The D1 lane keeps all but one core because its cases wait on workerd I/O: three workers cost about 300 ms per case against two and finish the lane ~11 s earlier. The 3 s CI probe is the headroom proof — the shipped 5 s budget carries at least 1.67x margin on a real runner, so no `testTimeout` override was added. Local four-core affinity reproduces CI CPU pressure but not CI slowness (db lane 36 s local against 96 s CI), so only a CI run can prove a budget fix; job annotations list the offending cases without needing log access.

Still booting a runtime per case: `forms.test.ts`, `schema.test.ts` and `poll-eligible-emails.test.ts` need only a fresh binding and can be pooled. The migration tests are deliberately left alone — `migration.test.ts` needs two independent databases inside one case.

### Experiments not adopted

- **Clone a migrated D1 template:** all 32 cases passed on every run; the clones matched fresh replay across 66 schema entries and 20 tables and stayed isolated under simultaneous writes. Warm median fell from **6.158 to 5.542 s**; peak PSS fell from **932.4 to 912.3 MiB**, with overlapping ranges. Building the template and mapping binding files added **1.130 s**, so the tested cohort would lose about 0.51 s including startup. Miniflare shutdown left **571 KiB in WAL**; a safe physical copy required offline checkpointing and an internal storage layout. Keep replay. Separately, the pinned compatibility converter ignored `d1Persist`; the optional capacity file inspection still merits checking.
- **Serialize the lanes:** isolated D1 with file parallelism disabled used **0.74 GiB** but took **87 s**. The isolated fast and browser lanes peaked at **1.00 and 1.29 GiB**. "Lowering nominal worker caps alone kept the parallel hook near **3.7-3.8 GiB**" was measured with caps that were never applied, so it says nothing about memory and the number should not be reused. Staggering the short lanes was never needed: once the caps became effective, db=3 / fast=2 finished all three lanes in **37.8-41.4 s** at four-core affinity without touching the 5 s case budget.
