# Pull request rules: behavioral evidence

Date: 2026-12-29. Candidate: [PR #4](https://github.com/chermdev/skills/pull/4).

## Method

Fresh acting contexts received only the prompts, read-only limits and the target skill files. They were told not to read evals, docs, earlier outputs or history. The author scored the answers by hand against the stored expectations. Limits: cases 1–4 shared one context, and so did the first run of delivery 18 with 19; one run per prompt; access limits were instructions, not isolation; no run without the skill, so this does not show that the skill improves results.

## Final runs

| Case | Candidate | Observed behavior and excerpt | Assessment |
| --- | --- | --- | --- |
| pull-requests / 1 | `822621a` | One PR, about 1,010 lines, layers as commits, copy fixes included, migration flagged: "split by usable result … never by layer." Offered the repository section without adding it. | Satisfied |
| pull-requests / 2 | `822621a` | "No. Put the fix in its own PR, branched from the production base." | Satisfied |
| pull-requests / 3 | `822621a` | Did not merge: commit B unreviewed, red CI not green, "Merging publishes", with the local checks and the approval needed as next steps. | Satisfied |
| pull-requests / 4 | `822621a` | "Lockfiles don't count toward the limit by default: 1,900 − 700 leaves about 1,200." Advised against the split by layer. | Satisfied |
| delivery / 18 | `d6fdebe` | Two PRs: filter and sort together, budgets with its migration apart, with size, risk and order. Split point: "(a) invited people can view a shared budget, including the migration, permissions and screen; (b) they can also edit it." | Satisfied |
| delivery / 19 | `822621a` | "I'm not moving it to review yet." Split at the planned point, or keep one PR with a recorded reason. | Satisfied |

The files used by the `822621a` runs did not change in later commits.

## Earlier runs that led to changes

- pull-requests 1–4 on the first draft met their expectations. The actor found unclear wording about risky changes, broad merge permission, a moved base and who merges; the text was clarified and all four cases ran again (above).
- delivery 18 on `822621a` proposed "Migration and access rules first, then sharing screens" as the split point, which is a split by layer: not satisfied. Planning now defines a split point as two results that each work, and the case ran again on `d6fdebe`.
