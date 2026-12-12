# Verification

Compared baseline `d00e28d8d730afc78acf6b2aa59ab09a815a1db9` with guidance candidate `2d52ad580474dedf679b8b4ca8075ddf92603e3d` in separate clean detached local clones. The timed gate ran the tracked secret guard, pinned `ci` controls profile, preflight, smoke prerequisite import, full verbose unittest discovery and local context shim. Both sides used Linux WSL2, Python 3.12.3 and the same ready pinned controls environment. The gate included one uncounted warmup per side and reversed the order in pair 2.

| Pair | Baseline | Candidate |
| --- | ---: | ---: |
| 1 | 11.69 s | 11.88 s |
| 2 | 11.34 s | 11.93 s |
| 3 | 11.29 s | 11.48 s |
| Median | 11.34 s | 11.88 s |

The candidate took longer in all three pairs. Baseline range was 11.29–11.69 seconds and candidate range was 11.48–11.93 seconds. Most of the difference appeared inside unittest discovery. The ranges overlap, and this sample does not distinguish timing variation from the cost of the added records.

The suite executed the same 99 unittest IDs in each run and reported zero skips. The supplemental result logger compared subtest descriptions separately. It normalized the detached checkout root and the callback address in lambda descriptions. All 93 subtests matched and passed on both sides. The same seven controls passed in every timed report. The pinned controls, fixture implementation, tests, prior archived efficiency plan and workflow are byte-identical. The targeted scratch mutation in [the reuse record](reuse.md) makes the current-workflow-attempt check fail for the intended reason.

The existing `context` workflow still covers pull requests, `main` pushes and manual dispatch. It checks out the PR head or event SHA, runs the PR-only tracked commit range when applicable, and uploads `controls-report`. The protection rule requires the same named `context` job. The local timing includes the additional shim entry point and excludes runner setup and artifact upload. The hosted candidate and artifact are checked separately on the exact revision.
