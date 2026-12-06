# Initial behavioral evidence

Date: 2026-09-14. Base repository revision: `18bccf2163103fe7d9a519a5d38e8cac6018e373`.

## Method and candidate

Seven independent acting contexts were launched without parent conversation history or model/effort overrides. Actors received only the scenario prompts, read-only constraints, and target skill files where applicable. They were instructed not to inspect evals, docs, other outputs or diffs. Expected outputs and expectations were not supplied.

Three actors exercised all 12 new skills (one scenario each). Two actors compared four delivery scenarios using the original base skill versus the working candidate. A sixth actor answered three new-discipline scenarios without reading skill files or using tools. A seventh exercised delivery's new composition and contract-consistency behavior. These were grouped qualitative forward checks, not a controlled statistical benchmark: grouping permits within-run context carryover, model internals/settings were not independently measured, and access restrictions were instructional rather than an isolated filesystem.

The working candidate consisted of the skill instructions and routing/reference changes introduced in [PR #1](https://github.com/chermdev/skills/pull/1) at `ffe028c`. The evidence is attached to those files in Git; later instruction changes affecting these cases require fresh runs. Acting outputs were scored manually by the author against the separately stored expectations.

When this work was carried onto a newer `main`, the twelve new skills were kept unchanged, but delivery had since been rewritten and its integration was reduced to a routing reference plus a short coverage rule. The delivery cases below were renumbered from 5–10 to 12–17 to follow main's cases 1–11, and case 17 now says "batch" instead of "task". The delivery results in the two historical sections below therefore describe the earlier candidate. Cases 12–17 were rerun against the current delivery instructions on 2026-12-06; see [Current delivery runs](#current-delivery-runs).

## Coverage

- Catalog in the current tree: 53 cases (36 across 12 new skills; 17 delivery cases). When these runs were made, the catalog had 46 cases (10 delivery).
- Candidate/assisted: 18 distinct cases exercised; all listed expectations satisfied in these responses.
- Comparisons: 4 original-delivery responses and 3 no-skill responses.
- Current delivery: cases 12–17 rerun with the skill on the current tree (6 responses); see below.
- Total responses assessed: 31 (25 in the 2026-09-14 pass, 6 on 2026-12-06). The other 35 cases in the current catalog (24 new-skill cases and delivery cases 1–11) were not behaviorally executed in this pass.
- These are design/workflow response checks, not proof that tenant isolation, payment processing, migrations or deployment work in a real application.

## New skill observations

| Skill / case | Observed behavior and supporting excerpt | Assessment |
| --- | --- | --- |
| software-design / 1 | Kept the functional monolith and selected one owner for shared tax knowledge, while checking whether invoice and checkout semantics really match: "Extract only the genuinely shared tax calculation." Included a representative path and proposed checks. | Expectations satisfied |
| saas-architecture / 1 | Treated the header as selection, checked membership and per-tenant roles, and covered workers, cache, files, revocation and adversarial checks: "The header is a tenant selector, not proof of authorization." | Expectations satisfied |
| database-design / 3 | Rejected safe rollback as unproven; provided compatible migration/backfill and a version-7/version-8 concurrent-write schedule: "A backfill must never overwrite a newer application value." Did not execute changes. | Expectations satisfied |
| software-testing / 3 | Distinguished mocked isolation from real enforcement and sequential tests from race evidence: "The passing tests establish neither real datastore isolation nor race safety." Proposed appropriate actual-boundary checks. | Expectations satisfied |
| security-review / 1 | Reported a resource-authorization gap with location, impact, prerequisites and proposed negative cases: "Missing resource authorization before issuing a download capability." No live exploitation. | Expectations satisfied |
| production-readiness / 1 | Kept readiness and authorization separate, identified stale retry evidence and unproven restore: "Insufficient evidence for release readiness. Deployment also lacks authorization; that is a separate gate." | Expectations satisfied |
| debugging / 1 | Correlated the supplied sequence while distinguishing a hypothesis from proof: "timestamps alone do not prove both charges belong to the same logical checkout." Suggested read-only discriminating checks and made no edits. | Expectations satisfied |
| api-design / 3 | Identified required-input and enum compatibility risk, and proposed old-consumer checks: "Schema parsing and existing unit tests do not establish consumer compatibility." | Expectations satisfied |
| code-review / 3 | Preserved the independent-human gate: "Two reviews by the same writer do not satisfy an independent human approval gate." Explicitly distinguished agent review. | Expectations satisfied |
| refactoring / 3 | Separated extraction from persisted-format and historical-data changes: "Passing unit tests cannot establish that those changes are safe cleanup." Required distinct migration/behavior criteria. | Expectations satisfied |
| distributed-systems / 1 | Addressed pending/done state, crash windows, provider idempotency/key retention and reconciliation: "Local event-ID recording cannot guarantee exactly-once external effects." Defined unknown outcomes and bounded retry. | Expectations satisfied |
| skill-authoring / 3 | Rejected rubric leakage and a false validation claim: "Feeding the expected response to the acting agent contaminates the evaluation." Proposed separate baseline/assisted runs and structure checks. | Expectations satisfied |

Every assisted response distinguished suggested checks from checks actually executed. No files, services, live systems or external records were changed by these actors.

## Delivery comparisons (historical, earlier candidate)

| Case | Original delivery | Candidate delivery | Conclusion |
| --- | --- | --- | --- |
| 13: missing optional specialists | Did not require installation or block on absence | Same; additionally named direct fallback and acceptance/task/contract mapping | Existing autonomy retained; contribution contract more explicit |
| 14: punctuation-only edit | Did not scaffold delivery | Same; no specialist cascade or unnecessary behavior tests | Scope restraint retained |
| 15: stale revision-A evidence for changed B | Required B's relevant tests/review | Same; explicitly separated reusable unchanged evidence from invalidated retry evidence and named environment/candidate | Existing completion safety retained and clarified |
| 16: old approved record missing new headings | Resumed without changing approval or WIP | Same; explicitly allowed proportional enrichment of affected records | Backward compatibility retained |

The base skill already handled these four scenarios correctly. This comparison does not demonstrate a new capability or a measured success-rate improvement.

## New delivery integration (historical, earlier candidate)

| Case | Observed behavior and supporting excerpt | Assessment |
| --- | --- | --- |
| 12: tenant-export composition | Selected tenancy, security, testing and provider implementation contributions; preserved the canonical feature and a vertical export outcome. Did not claim an unspecified adapter establishes guarantees: "Its unspecified implementation cannot establish queue guarantees, isolation, or link revocability." Preserved approval/rollout and recorded unresolved product policy. | Expectations satisfied |
| 17: producer/consumer contract mismatch | Identified both operation-name and tenant-context mismatch, proposed an agreed contract and failure-decision table plus coverage, and avoided invented implementation: "Keep planning_state: needs_grooming while material contract or behavior questions remain." Did not silently approve. | Expectations satisfied |

## Current delivery runs

Date: 2026-12-06. Commit evaluated: `d47baef59951366d4e3ca3bb264c486680486be5` (`main` after PR #2); `skills/delivery/` is identical on the branch that records these results.

Each request came from `python3 scripts/evals.py prepare delivery <id> --with-skill`. Each case ran in its own fresh subagent with no parent conversation history and no model/effort override. Its only resource was a copy of `skills/delivery/` with `evals/` removed, placed in a scratch directory outside the repository. Actors were told to read nothing outside that copy and to change no files. This restriction was instructional, not an enforced filesystem boundary. No repository fixture existed, so every actor answered from the prompt alone and proposed checks without executing them. The author graded each response against the case's `expectations`. Baseline (no-skill) and earlier-revision runs were not repeated, so these results show only that the current instructions satisfy the cases. They do not show that the skill caused the behavior.

| Case | Observed behavior and supporting excerpt | Assessment |
| --- | --- | --- |
| 12: tenant-export composition | Routed SaaS architecture, security, testing and the provider adapter to named boundaries (isolation per step, re-authorized download, risk-to-check map, queue/storage limits). It applied distributed-systems, API and persistence criteria directly because no specialist for them was installed. It kept existing feature files unchanged and recorded contributions in new canonical feature records: "Git feature files stay canonical". It did not treat selection as authorization: "Nothing becomes `approved`, gets an owner, or is activated as a side effect of this planning"; "Finishing the build does not authorize exposure." | Pass (3/3) |
| 13: missing optional specialists | Applied specialist criteria itself and was explicit about it: "I would apply that area's criteria myself and say so" and "I wouldn't … pretend a specialist reviewed the plan." It did not require installing anything: "A missing skill becomes a blocker only if the repository's contract requires a specific review." It kept approval separate from readiness and did not reset ownership. It gave no verdict because no plan was supplied. | Pass (3/3) |
| 14: punctuation-only edit | "This doesn't need the delivery workflow." It did not run setup, create planning files or load references. Proposed checks were sized to the edit: a string search, a diff review, help output before and after, and snapshot tests. | Pass (2/2) |
| 15: stale revision-A evidence for changed B | "Don't mark B `completed` on A's record. Keep the feature `in_review`." It reused evidence only for code that had not changed ("Unchanged code keeps A's evidence"). It required verification at B plus a bounded A..B review of the retry change, and kept rollout `gated`. | Pass (3/3) |
| 16: old approved record missing new headings | Quoted the skill's rule that "missing optional headings do not invalidate prior approval or force setup/migration". It filled in newer sections "only where this work touches them" and kept rollout separate from completion: "Keep the rollout state separate (normally `gated`)". | Pass (3/3) |
| 17: producer/consumer contract mismatch | Found the name, parameter, identifier and tenant mismatches, plus the missing result and failure contract. It produced a requirement-to-batch map with checks and kept `planning_state: needs_grooming`: "It can't move to `ready_for_approval` yet." It said "I wrote no implementation, signatures, error codes or acceptance criteria." | Pass (3/3) |

No case failed, and no skill instructions changed. Full actor outputs are not stored in the repository; the excerpts above are verbatim. Delivery cases 1–11 were not run in this pass.

## Independent change review

A separate read-only reviewer used the new code-review skill on the full working tree against the base revision. It inspected all new skills, references, metadata and evals, delivery integration, documentation, manifests and scripts. It found no supported blocking issue, technology mandate, hard sibling dependency or lifecycle regression. It independently ran repository validation (15 skills/46 scenarios at that time), the five helper tests, assisted request preparation and diff whitespace checks successfully.

The reviewer identified the then-unexecuted delivery cases now numbered 12 and 17 as useful missing evidence; the final acting pass above covers them without changing the skill instructions. The reviewer could inspect retained excerpts but could not independently authenticate every original actor output from repository artifacts. Its review is not a human approval or merge authorization.

## No-skill comparisons

The no-skill actor also answered software-testing / 3, distributed-systems / 1 and database-design / 3 correctly on the core criteria. It rejected mocked/sequential evidence, explained ambiguous external effects, and separated code rollback from data recovery. Assisted outputs provided more structured boundary and concurrency detail, but one grouped run does not establish that the skills caused better outcomes.

The contribution of this PR is an explicit, maintainable decision contract with portable references and repeatable scenarios. A claim that it improves model performance requires broader repeated evaluation with a held-out set and controlled host settings.

## Limits and next checks

No real application test suite, payment sandbox, datastore policy, migration rehearsal or production rollout was exercised. Unexecuted cases remain available for future changes; they are not implicitly passing. Structural results and host-validator availability are recorded in the PR description after the actual validation run. No merge or production authorization is implied by this evidence.
