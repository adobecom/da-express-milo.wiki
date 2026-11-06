# Agentic QA Process

**Status:** Proposed team standard  
**Maintainer:** Frontend Team  
**Last updated:** 2026-11-04

## Purpose

This process lets an agent collect repeatable QA evidence while keeping release judgment with a human reviewer. It combines:

- image-based comparison of a block between two Git refs;
- targeted Nala/Playwright interaction and integration tests;
- optional video evidence for stateful flows; and
- a consistent report that links every finding to reproducible evidence.

The agent may execute, summarize, and triage. It must not approve a visual change merely because a numeric threshold passed.

## Recommended operating model

Use progressive evidence rather than running every check on every change.

| Change type | Required evidence | Conditional evidence |
| --- | --- | --- |
| Shared block CSS, markup, or responsive layout | Comparison report across every affected page; targeted Nala scenario | Full-page comparison when surrounding layout can move; locale coverage when text direction or copy length matters |
| Interaction or state-management change | Targeted Nala assertions on the feature branch | Passing video for reviewer comprehension; run the same scenario on the baseline when the claim depends on before/after behavior |
| Cross-block or service integration | Nala integration flow with observable assertions | Video for long or multi-step flows; traces for debugging failures |
| Authenticated or personalized flow | Signed-in Nala project and sanitized evidence | Video only after confirming that credentials, account data, and personal information cannot appear |
| Internal refactor with no intended UI change | Relevant automated tests; comparison for any touched shared block | Interaction video is normally unnecessary |

Video is review evidence, not a test oracle. Assertions determine pass or fail; video helps a reviewer understand timing, transitions, focus, overlays, navigation, and multi-step behavior.

## Required inputs

Before execution, the agent needs:

1. Feature branch pushed to `origin`.
2. Baseline ref, normally `stage`.
3. Changed block or feature name.
4. Acceptance criteria and expected visual or behavioral differences.
5. Required locales, browsers, devices, authentication state, and feature flags.
6. Known dynamic content, personalization, animation, or third-party dependencies that may create noise.
7. A PR or ticket where the evidence summary will be reviewed.

If acceptance criteria do not identify the expected change, the agent may collect evidence but must report the verdict as `needs-review`, not `pass`.

## Evidence levels

### Level 1: Automated contract checks

Run the smallest existing unit and Nala tests that cover the changed contract. Add a test only when the change introduces a new observable contract that existing tests do not cover.

A useful interaction test asserts outcomes such as:

- visible state and content;
- navigation destination;
- focus movement and keyboard behavior;
- dialog, drawer, or menu state;
- network-backed result or error state; and
- persistence across a reload when persistence is part of the contract.

A click with no observable assertion is not sufficient evidence.

### Level 2: Image comparison across environments

Use the repository comparison tool for every changed shared block. It discovers all authored pages that reference the block, captures the baseline and feature branch in parallel, and generates pixel diffs plus a JSON summary.

From the repository root:

```bash
node .claude/tools/comparison/compare-branches.mjs \
  --block="<block-name>" \
  --branch="<feature-branch>" \
  --base="stage"
```

Useful options:

```bash
# Include surrounding layout when the block may change page flow.
--mode=both

# Override the inferred .<block-name> selector.
--selector="<css-selector>"

# Compare a synced locale. Repeat the flag for more locales.
--locale="de"

# Compare every locale already synced locally.
--all-locales
```

The default `element` mode is preferred for shared blocks. Use `full` or `both` only when the change can affect surrounding content.

The result is written to:

```text
.qa-screendiff/<block>/comparison-<base>-vs-<branch>.json
```

Package a portable HTML report for reviewers who do not have the checkout:

```bash
node .claude/tools/comparison/package-report.mjs \
  --input=.qa-screendiff/<block>/comparison-<base>-vs-<branch>.json
```

For a focused report, include only actionable buckets:

```bash
node .claude/tools/comparison/package-report.mjs \
  --input=.qa-screendiff/<block>/comparison-<base>-vs-<branch>.json \
  --bucket=major \
  --bucket=minor \
  --bucket=branchOnly404
```

#### Comparison interpretation

- `branchOnly404`, `bothErrored`, and incomplete captures block sign-off until explained or rerun.
- `major` means inspect, not automatically fail. Dynamic content and height changes can produce large percentages.
- `minor` must still be reviewed. A small control can be a meaningful change while occupying few pixels.
- A large `heightDeltaPx` can indicate different content length rather than broken styling. Inspect the diff image and both environment URLs.
- Expected diffs must map to acceptance criteria. Unexplained diffs remain findings.
- Same-content, same-state capture is a requirement. Pause animations and stabilize dynamic data where the test permits it.

Current limitation: the repository comparison capture uses a fixed `1440x900` viewport. Until the tool supports multiple viewports, mobile and tablet behavior must be covered by the corresponding Nala projects or a targeted browser check. Multi-viewport image comparison is a high-priority capability gap.

### Level 3: Interaction and integration tests

Run only the relevant Nala test file or tag against the feature branch:

```bash
npm run nala <feature-branch> -g=@<tag> project=express-live-chromium
```

Or target one test file:

```bash
npm run nala <feature-branch> <name>.test.cjs project=express-live-chromium
```

Select additional projects when risk requires them:

- `express-live-firefox`
- `express-live-webkit`
- `mobile-chrome-pixel5`
- `mobile-safari-iPhone12`
- `express-login-chromium` for signed-in tests

For a regression claim, use the same test, data, browser project, and flags on the baseline and feature branch. A branch-only passing run proves the contract; paired runs prove the change relative to the baseline.

The current Playwright configuration already retains:

- screenshots on failure; and
- a trace on the first retry.

Traces are better than video for debugging because they include DOM snapshots, actions, network activity, and timing.

### Level 4: Optional video evidence

Record video when motion or sequencing is material to review:

- modal, drawer, menu, and focus transitions;
- drag, upload, canvas, or editor interactions;
- multi-step integrations;
- animation regressions; or
- a failure that is difficult to explain with a screenshot and trace.

Do not record every suite by default. Video increases runtime and artifact storage, and it can expose account or personal data.

#### Required enablement

Video recording is not enabled in the current `playwright.config.cjs`. Add an opt-in configuration before treating video as an agent-supported command. The recommended contract is:

- `NALA_VIDEO=off` by default;
- `NALA_VIDEO=retain-on-failure` for CI diagnosis; and
- `NALA_VIDEO=on` for a deliberately selected passing flow that needs human review.

The Playwright `use.video` setting should read that value without changing the existing screenshot and trace policies. After enablement, an agent-ready invocation is:

```bash
NALA_VIDEO=on npm run nala <feature-branch> \
  -g=@<interaction-tag> \
  project=express-live-chromium
```

Record one scenario per video where practical. The evidence summary must state environment, browser project, test name, data state, and whether the recording is baseline or branch.

For a comparative interaction review, provide two recordings produced by the same scenario:

1. `baseline-<scenario>.webm`
2. `branch-<scenario>.webm`

Do not use a screen recording as the only evidence of correctness. Keep the Nala result and assertions with it.

#### Video privacy and retention

A recording must not contain:

- passwords, session tokens, or developer tools showing secrets;
- real customer or employee personal data;
- private account content; or
- unrelated desktop windows and notifications.

Use controlled test accounts and synthetic data. If sanitization cannot be guaranteed, omit video and use a Playwright trace with access restricted to the engineering team.

Recommended retention:

- keep passing review videos for the life of the PR;
- keep failure evidence until the finding is resolved;
- rely on the CI artifact retention policy rather than committing media to Git; and
- remove local `.qa-screendiff` and `test-results` evidence after the review is complete.

## Agent execution flow

1. **Scope risk**
   - Read the diff, ticket, and acceptance criteria.
   - Identify changed blocks, affected pages, interaction paths, locales, devices, and auth state.
   - Choose evidence levels from the table above.

2. **Establish reproducibility**
   - Confirm both refs exist remotely.
   - Use identical content, flags, account state, browser project, and test data where a comparison is claimed.
   - Record exceptions before running tests.

3. **Run contract checks**
   - Execute the narrowest relevant unit and Nala tests.
   - Capture exact commands, result, retries, and artifact paths.

4. **Run visual comparison**
   - Use the comparison tool for each changed shared block.
   - Inspect every error, missing capture, major diff, and minor diff.
   - Package the HTML report when a reviewer cannot access local artifacts.

5. **Record selected flows**
   - Use video only for interactions chosen during risk scoping.
   - Prefer paired baseline/branch recordings when the visual sequence itself changed.
   - Verify privacy before sharing.

6. **Triage, do not overrule**
   - Classify each result as expected, regression, infrastructure noise, or needs human review.
   - Rerun suspected noise once under the same conditions.
   - Never hide a finding by increasing the pixel threshold without documenting why.

7. **Publish the evidence summary**
   - Link the visual HTML report, videos, traces, environment URLs, and failing test output.
   - Ask a human to approve all expected visual differences and any behavior that cannot be asserted deterministically.

## Standard evidence summary

Use this format in the PR or ticket:

```markdown
## QA evidence

- Scope: <blocks, pages, flows>
- Baseline: <ref and URLs>
- Candidate: <ref and URLs>
- Acceptance criteria: <ticket or concise list>

### Automated checks
- `<command>` — PASS | FAIL | BLOCKED

### Visual comparison
- Report: <artifact link>
- Coverage: <block, page count, locales, viewport>
- Buckets: <identical/minor/major/errors>
- Expected differences: <list with acceptance-criteria mapping>
- Unexplained differences: <list or none>

### Interaction evidence
- Scenario: <test and browser project>
- Result: PASS | FAIL | BLOCKED
- Video: <baseline link> | <branch link> | not recorded
- Trace/screenshots: <links or none>

### Agent verdict
PASS | FAIL | NEEDS-REVIEW | BLOCKED

### Human review required
- <specific visual or behavioral decisions>
```

## Sign-off rules

The agent may report `PASS` only when:

- required assertions pass without an unexplained final retry;
- comparison captures are complete;
- every visual diff is explained by acceptance criteria or approved by a human;
- no candidate-only 404 or environment error remains;
- required device, locale, and authentication coverage is complete; and
- all evidence is accessible to the reviewer.

Use `NEEDS-REVIEW` for unexplained but reproducible visual or behavioral changes. Use `BLOCKED` for unavailable environments, missing test data, authentication failure, incomplete captures, or inaccessible evidence. Use `FAIL` for an observed contract violation or regression.

## Capability assessment and priorities

| Capability | Current state | Requirement | Priority |
| --- | --- | --- | --- |
| Affected-page visual diff | Available through `.claude/tools/comparison/compare-branches.mjs` | Keep as the standard shared-block visual check | Required now |
| Portable visual report | Available through `package-report.mjs` | Publish as a PR/CI artifact instead of a local-only path | Required now |
| Desktop browser integration | Available through Nala/Playwright | Run only risk-relevant tests and projects | Required now |
| Mobile and cross-browser interaction | Available through Nala projects | Include when responsive or browser-specific risk exists | Required now |
| Multi-viewport image comparison | Not available in the repository tool; capture is fixed at `1440x900` | Add named mobile, tablet, and desktop viewport support and report the worst result per page | High |
| Passing-flow video | Not configured | Add opt-in `NALA_VIDEO`; never enable globally by default | High for interaction-heavy work |
| Failure debugging | Screenshots and first-retry traces are configured | Upload artifacts with stable links and retention | Required now |
| Standard machine-readable QA manifest | Comparison emits JSON; Nala and video evidence are separate | Add one manifest that records refs, commands, results, artifacts, and verdict | Medium |
| Automatic PR comment | Not standardized | Render the manifest into the evidence-summary format | Medium |
| Automatic merge gate | Not recommended from pixel percentage alone | Gate deterministic failures and missing evidence; keep visual intent human-approved | Later |

## Minimum viable rollout

1. Adopt the evidence summary and sign-off rules.
2. Require the existing comparison tool for shared-block changes.
3. Require targeted Nala assertions for interaction and integration changes.
4. Upload the portable comparison report, screenshots, and traces as review artifacts.
5. Add opt-in Playwright video support for selected scenarios.
6. Add multi-viewport comparison before using image results as a responsive QA claim.
7. Add a manifest and PR comment automation only after the manual process is stable.

This order delivers useful agent-assisted QA immediately without pretending that image thresholds or recordings replace test assertions and human review.
