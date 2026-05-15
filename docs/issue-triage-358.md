# Issue cleanup proposal for #358

This is a small triage pass over older open issues that look stale, superseded,
or suitable for a tightly scoped follow-up PR.

| Issue | Suggested action | Rationale |
| --- | --- | --- |
| #224 | Close as obsolete | Python 2 CI is no longer aligned with the current maintenance direction; #355 asks to remove Python 2-era Travis support and focus on Python 3 compatibility. |
| #245 | Close after #355 lands | The MANIFEST cleanup requested here is already covered by active #355 maintenance PRs (#362/#363). |
| #277 | Close as superseded | Travis-specific functional-test repair is stale if Travis support is removed; keep future validation in pytest/Makefile/PBS sample checks instead. |
| #288 | Close after Slurm support lands | The Slurm command references are now being converted into implementation/test coverage through #356 and the active Slurm PRs. |
| #289 | Rebase or replace #306 | The SGE multi-slot issue has user-provided qstat XML and an old small PR; a refreshed PR against `develop` is the cleanest resolution path. |

If this direction looks right, the next small PR after this triage should be the
#289/#306 SGE slot-accounting refresh, because it is narrow and already has
historical test data in the issue thread.
