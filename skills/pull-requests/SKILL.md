---
name: pull-requests
description: Decide what goes in each pull request, prepare it with evidence, and merge or publish it safely in any repository. Use before opening, splitting, combining, marking ready or merging a PR, when planning work that will become PRs, and when a repository has no PR rules. Judging the code itself is code review.
---

# Pull Requests

Every PR costs a review, a CI run and the owner's attention. Aim for few PRs, each complete, checked and safe to merge.

## Repository rules first

Read the repository's PR and release section (`AGENTS.md`, `CLAUDE.md` or what they link to). It overrides the defaults here. Where it is silent, use these defaults. When it has no such section, say so and offer the text in `assets/agents-section.md`, filled in from evidence in the repository; do not add it unasked to an unrelated PR.

## Decide the contents before coding

Whoever plans the work also plans the PRs. For each PR write down:

- the result someone can use or observe when it merges;
- what it includes, and what is left for another PR;
- the expected size, and where to split it if it grows;
- whether it has a migration, a native change, or a change to authentication, billing or permissions;
- what must merge before it.

Defaults:

- One PR per complete feature. Its layers and steps are commits, not PRs.
- Join small related changes, above all when they touch the same files or need the same checks.
- Expect a split past about 1,500 changed lines, not counting lockfiles, generated files and snapshots. Split into parts that each work and can merge alone, never by layer to meet the number.
- Keep apart: an urgent fix, an unrelated bug, and a change that must be released or rolled back separately, such as a migration that rewrites existing data. A migration or permission change that only serves the feature stays with it.
- Avoid stacks. Each PR in a stack is reviewed and tested again when the one below it changes.

Compare the plan with the real diff before asking for review. If it grew past the plan, split it or say why it stays whole.

## Open and prepare

1. Keep it a draft while it changes. Check whether drafts skip CI in this repository; do not assume it.
2. Run locally the checks that match the change: lint, types and tests; database tests and migration order; the affected journey on a device or browser; accessibility.
3. Describe what changes for the user, how to test it, the evidence (commands and results, before and after for visible changes), what was not checked, and the risk.
4. Bring the branch up to date with its base, then mark it ready. Do it just before review, not after every change to the base, because it spends CI minutes and reviewer time.

## Merge

- Find out what a merge triggers before the first one: deploy workflows, Git integrations of the hosting provider, migrations. If merging publishes, the merge needs the same permission as a release.
- Merge only the commit that was reviewed and tested. A later push needs both again for what changed. If only the base moved, the tests must pass on the combined result; review again only what overlaps or conflicts.
- Red or missing CI is not green. If CI cannot run, name the reason, run the same checks locally and leave the decision to the owner. A general "merge the safe ones" does not cover missing CI or a merge that publishes.
- A comment review is not an approval. If the repository does not say who may merge, the owner does.

## Publish

Merging, deploying, submitting to a store and tagging are separate permissions; one does not imply another. Prefer merging without publishing, then publishing one tested commit on request. A migration that reaches production before the new code must work with the old code too.

## Report

Name the PR and commit, the checks that ran and their results, what did not run, and the next action with who takes it.
