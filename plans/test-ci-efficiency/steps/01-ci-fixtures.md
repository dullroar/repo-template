---
id: 01-ci-fixtures
status: pending
depends_on: []
touches:
  - .github/workflows/context.yml
  - tests/test_prit.py
  - tests/test_workflow.py
lane: none
gate: python3 -m unittest discover -s tests && python3 scripts/check_context.py && python3 scripts/plan_preflight.py --all
---

# Cover the shipped template while sharing setup

Run ordinary unittest discovery once in the existing context job, including
shortcut, preflight, workflow, /prit, secret and smoke tests. Replace the
standalone shortcut test in this job since discovery includes it. Preserve
the required context job, all existing events and triggers, strict guards,
controls profile, pin, report artifact, read-only permissions and action SHAs.
On PR explicitly check out the full head SHA. The merge helper will require
that head to include the current default base. Keep full history for old-copy
and range checks.

Use the pinned control environment once for the command and smoke tests.
The existing check_context.py cache bootstrap can supply that environment
to the hosted workflow while leaving the formats and checks intact. Ensure
the complete hosted suite has its pinned dependencies and history. Report
the current tests that would silently skip if setup is missing. Refactor
test_prit.py to build an immutable seed fixture once per module and copy it
into an isolated temporary location for each test. Bound cleanup to scratch
directories. Check that tests which write refs cannot affect another case.
Keep fake service state isolated. Record baseline and after timings, counts,
and which distinct tests and workflows still execute.
