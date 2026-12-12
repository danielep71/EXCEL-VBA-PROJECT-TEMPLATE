<div align="center">

# 📜 Changelog

### Release history for {{PROJECT_NAME}}

[![Format](https://img.shields.io/badge/Format-Keep_a_Changelog-0969da?style=flat-square)](https://keepachangelog.com/en/1.1.0/)
[![Versioning](https://img.shields.io/badge/Versioning-SemVer-6f42c1?style=flat-square)](https://semver.org/spec/v2.0.0.html)
[![Dates](https://img.shields.io/badge/Dates-YYYY--MM--DD-217346?style=flat-square)](#date-and-version-rules)
[![Staging](https://img.shields.io/badge/Staging-Unreleased_first-d97706?style=flat-square)](#unreleased)
[![Contributing](https://img.shields.io/badge/Changes-Contribution_guide-2ea44f?style=flat-square)](CONTRIBUTING.md)

<br>

**User-visible history · Explicit compatibility · Reproducible evidence · Immutable releases**

</div>

---

All notable changes to **{{PROJECT_NAME}}** are documented here.

This changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and [Semantic Versioning](https://semver.org/spec/v2.0.0.html). It records
released behavior and material unreleased changes; it is not a commit log, issue
tracker, or substitute for release evidence.

Define the versioned public surface—API, behavior, defaults, errors, data
formats, compatibility, and supported environments—in maintained project
documentation before the first functional release.

---

## 🧭 Maintenance policy

- Add material changes under **Unreleased** in the same pull request as the
  behavior or documentation they describe.
- Write from the user's perspective: describe the observable result, contract,
  compatibility impact, and migration need.
- Link the owning issue or pull request when it contains useful engineering
  detail.
- Keep entries concise; do not duplicate implementation notes already preserved
  in source, issues, or technical documentation.
- Record only validation actually performed. State skipped environments and
  known limitations plainly.
- Move Unreleased entries into a dated version section on the release-section
  cut/freeze date defined below.
- Do not edit a published release entry except to correct a demonstrable factual
  or link error; annotate material corrections instead of rewriting history.
- Never claim that a tag, binary, workbook, hash, test run, or environment was
  certified unless the evidence binds it to the released source.

See [CONTRIBUTING.md](CONTRIBUTING.md) for change and evidence requirements and
[SECURITY.md](SECURITY.md) for private vulnerability reporting.

<a id="date-and-version-rules"></a>

### Date and version rules

| Rule | Standard |
|---|---|
| Version | `MAJOR.MINOR.PATCH`, without the leading `v` in headings |
| Release heading | `## [X.Y.Z] - YYYY-MM-DD` |
| Date | Gregorian ISO `YYYY-MM-DD` release-section cut/freeze date; it may precede tag creation or publication |
| Ordering | Unreleased first; released versions newest to oldest by SemVer precedence; cut/freeze dates do not move backward |
| Comparison | Unreleased → latest tag; each later release → preceding tag; initial release → release tag |
| Patch | Backward-compatible correction or hardening |
| Minor | Backward-compatible capability |
| Major | Incompatible public-contract change |
| Pre-release | Strict SemVer identifiers; numeric identifiers have no leading zeros |

A repository may remain below `1.0.0` while its supported surface is still
forming. Pre-release status does not excuse undocumented breaking changes.

<details>
<summary><strong>Entry categories</strong></summary>

<br>

| Category | Use for |
|---|---|
| **Added** | New supported capabilities, APIs, files, or tests |
| **Changed** | Changes to existing behavior, contracts, tooling, or documentation |
| **Deprecated** | Supported behavior scheduled for removal |
| **Removed** | Removed capabilities or compatibility |
| **Fixed** | Corrected defects |
| **Security** | Safely disclosed security corrections |
| **Documentation** | Material documentation-only changes |
| **Validation** | Evidence actually produced |
| **Compatibility** | Upgrade or migration effects |
| **Known limitations** | Deliberate, unresolved boundaries |

Use only the categories needed by a release.

</details>

---

<a id="unreleased"></a>

## [Unreleased]

### Added

- `tools/prepare_release_evidence.py` assembles a canonical release's evidence
  with one command per side of the tag. `prepare` validates the Certify-Excel
  record, reads the hosted runs, live rulesets, external-link report and
  published Wiki through `gh api`, runs the local gates and writes
  `release-evidence.json` with the host-evidence binding computed. `bundle`
  runs the post-tag check and builds, verifies and rebuilds the certification
  bundle. It never signs, pushes or publishes (#195).
- `tools/publish_release.py` finishes a canonical release with one command and
  a confirmation before each publication. It signs the tag and pushes it only
  after the post-tag check passes, builds and signs the certification bundle,
  writes the release notes, creates the GitHub Release with the four files,
  closes the milestone and waits for a green *Release closeout*. A rerun
  resumes after the last completed step (#196).
- `tools/publish_wiki.py` publishes the Wiki from the candidate with one
  command: export, staged comparison, `Publish wiki from <sha>` commit,
  confirmation, push without force, then a fresh-clone byte comparison that
  writes `wiki-publication.json`. Published pages the bundle drops are removed
  only when named with `--remove-page` (#197).
  The release tools refuse a scratch directory that is, contains or lies
  inside the candidate checkout, and clone the Wiki with LF line endings so
  `core.autocrlf=true` cannot break the byte comparison.
- `tools/cut_release.py --version X.Y.Z` cuts a release candidate on
  `chore/cut-vX.Y.Z`. It moves the Unreleased entries into the dated section
  and updates the comparison links and VERSION. It then commits and runs
  release semantics on that commit; `--push` also opens the pull request
  (#198).
- `tools/run_clean_room_pilot.py` runs the clean-room maintainer journey of a
  template candidate on a new pilot repository and times every step:
  - template creation, initialization and the setup pull request;
  - provisioning by approved plan digest;
  - the Actions settings and a clean live settings check;
  - the `v0.1.0` cut, Excel certification, release evidence, tag, GitHub
    Release and a green closeout.

  It writes `clean-room-journey.md` and `.json`, records a failed step
  before stopping, then deletes, archives or keeps the pilot. A failed pilot
  is kept unless the maintainer confirms (#199).
- `tools/release_template.py --version X.Y.Z` releases the canonical template
  with one resumable command. It chains the cut, the reusable-workflow
  interface check, Excel certification, Wiki publication, the clean-room
  pilot, the external-link observation, the release evidence and the signed
  publication. A finished phase is skipped on the next run, and the maintainer
  confirms every push and publication (#201).
- The ui-component and application reference suites now execute the failure
  paths they previously only described (#89):
  - `ProgressTests` (14 cases; 98 assertions on Windows, 94 on macOS) runs the
    rollback of a begin that fails part-way, and a negative control in which a
    restoration defect must be reported, naming the property left behind.
  - `LifecycleTests` (19 cases, 137 assertions) runs a stop that cannot record
    the stop (`LIFECYCLE_ERROR_STOP_FAILED`), a rollback that reports
    "Rollback was incomplete." yet restores the other names, a successful
    start after a failed upgrade, and a negative control in which a recovery
    that claims a repair it did not record must be caught.

  `ProgressCore` gains a test-only fault seam (`SetFault`, `ClearFault`,
  `ERR_INJECTED_FAULT`), and `LifecycleCore.SetFault` gains the `stop` and
  `recover` steps and a `breakRestore` flag. Both are project-private and
  disarmed in production; the public façades are unchanged.

### Changed

- The external-link check reports the release links of the version in
  `VERSION` as pending publication while they return 404. These are
  `compare/vX.Y.Z...HEAD`, `compare/<previous>...vX.Y.Z` and
  `releases/tag/vX.Y.Z`. No `pending-publication` classification needs adding
  at the cut or removing after publication (#198).
- Removed the two temporary `pending-publication` classifications for the
  v1.3.0 comparison links now that the tag is published; both links again
  receive the normal anonymous external-link check.

## [1.3.0] - 2026-11-14

### Added

- One-command Excel certification. `tools/Certify-Excel.ps1` (or the
  double-click `Certify-Excel.cmd`) imports the configured VBA of a clean
  checkout into a new workbook, compiles it, runs every test module's entry
  point and every example, and leaves an evidence bundle next to the checkout;
  `tools/write_excel_evidence.py` writes and validates `host.json` from the
  logs, checks each suite's counts against the constants its source declares,
  fails the run when a configured suite or example was not run (#175), and
  writes `certification.md`. Each suite and example runs through a generated
  `CertificationRunner` wrapper with an error handler, so a failing suite is
  recorded and its log closed instead of stopping the run on Visual Basic's
  modal error window, and the summary names the raised error first (#178). A
  minimal-tier project, which keeps no host-evidence policy, runs in run-only
  mode: every suite and example is judged against its source, a workbook left
  open fails the run, and no `host.json` is written (#184). The new `TestLog` module is the print routine
  of every test module: `TestLog.Say` writes to the Immediate window and, while
  a certification log is open, to that suite's log, so a complete report is
  kept without reading the Immediate window; examples keep `Debug.Print`.
  `-RepoRoot` certifies a generated project with the template's tools
  (#86, #87, #88, #90).
- Live settings check and security provisioning.
  `tools/check_repository_settings.py` re-reads a repository at any time and
  compares it with the committed provisioning policy: features, description,
  topics, the selected labels, both baseline rulesets, the security features
  and the GitHub Actions settings. It sends GET requests only, reports each
  setting as `PASS`, `DRIFT`, `UNVERIFIED` or `NOT_APPLICABLE`, never passes a
  setting it cannot read, and exits 1 on drift or on an unverified setting. Its
  JSON record carries the observation time and the SHA-256 of the policy. It
  ships with full-tier generated projects. The provisioning policy gains a
  `security` section (private vulnerability reporting, Dependabot alerts and
  security updates, secret scanning, push protection) and an `actions` section
  (SHA pinning required, read-only default workflow permissions, no pull-request
  approval by Actions, fork approval for all external contributors, 90-day
  retention). The provisioner enables each required security feature, alerts
  before security updates, and never disables one; paused updates or an
  unreadable feature block the plan, and public-only features are kept as not
  offered on a private repository. Actions settings are checked, not written.
  The design follows `danielep71/MyTemplate`, recorded in
  `docs/DESIGN_PROVENANCE.md` (#161).
- Governance tiers. `initialize_repository.py --governance-tier minimal`
  generates a lighter project that keeps the four standard-library gates
  (`check_repo`, `check_vba_public_api`, `check_vba_jumps`,
  `check_release_semantics`) and their two helpers, a dependency-free *Static
  repository checks* workflow with the same **Repository integrity** job name,
  and CodeQL. Release evidence and provenance, host-evidence validation,
  documentation drift and external-link checks, local-action validation, the
  committed-whitespace and template-contract gates, label automation, Scorecard,
  Ruff/mypy, release closeout and the initializer stay in the default `full`
  tier. A minimal project retains 6 Python files (about 6,900 lines) instead of
  22 (about 18,500 lines), and 53–55 tracked files instead of 89–91, depending
  on the profile (one more with a social preview). The tier is recorded as
  `"governance_tier": "minimal"` in the generated profile and initialization
  record; `full` is never recorded, so existing generated repositories are
  unaffected. Documentation shared by both tiers uses tier blocks, and table
  rows or list items that reference only removed files are pruned. The template
  profile declares the tier matrix, which the canonical gate validates, and the
  initializer self-test generates every profile in both tiers and runs the four
  gates inside each minimal result. Portfolio drift and quality reports honour
  the recorded tier: the six controls a minimal project omits are
  `NOT_APPLICABLE`, never missing, and `release-integrity` and
  `template-contract-version` check the artifacts the minimal tier keeps. The
  tier narrows the recorded contract's rule set and changes no published rule
  set, so the contract version stays `1.2.0`; an evaluator that predates tiers
  reports the omitted controls as drift, never as a pass.
  `initialize_repository.py --upgrade-tier full`, run from a template checkout
  at the project's recorded contract, upgrades a minimal project in place from
  its recorded inputs. It adds full-tier files, replaces files still at their
  minimal version, three-way merges adopter edits that do not overlap a tier
  difference, keeps adopter deletions and never deletes. Any conflict stops it
  before writing. An unedited project upgrades to exactly the direct full-tier
  result. A recorded social preview is checked against the project, so an
  adopter's own preview image, absent from the template, no longer blocks the
  upgrade. The generated-profile CI matrix now covers every profile in both
  tiers, with and without a social preview (12 jobs). Each minimal job lints its
  generated workflows, runs the four gates, then upgrades in place and
  re-verifies the result as a full-tier project. Minimal-tier documentation no
  longer tells adopters to run the label workflows, consult Scorecard or run the
  initializer, lint and typing steps it removes; it describes manual label setup
  instead. The initializer self-test now also rejects a retained file that names
  a removed workflow by its display name (#90).
- Profile-owned components. `profiles.<profile>.owned_paths` names files that
  only that profile generates. The initializer deletes other profiles' owned
  files with their component entries and public-API manifest rows, and prunes
  documentation lines that referenced only them. The canonical gate requires
  every owned file in the template, rejects a file owned by two profiles, and
  rejects a generated repository that still lists another profile's files
  (#86).
- A substantive library-profile reference: neutral text and path utilities
  with fifteen supported declarations in `TextFacade` over a `TextCore`
  implementation. It has two constants (including the platform path
  separator), the `TextPadSide` enum, the `TextPathParts` type, and eleven
  functions for padding, whitespace, comparison, counting, splitting, joining,
  blank detection and path composition, splitting and sanitizing. Every
  rejected argument raises one invalid-argument code with the facade procedure
  as source. `#If Mac` selects the path separator, accepted separators, rooted
  forms and file-name rules; a name that cleans to the directory alias `.`
  or `..` is rejected on both platforms. `TextTests` (29 cases, 135
  assertions) covers every public member, each error rule and both platforms'
  expectations, and `TextExample` prints six deterministic operations. Only
  generated `library` projects receive the four modules (#86).
- A substantive ui-component reference: a progress session that owns the Excel
  status bar, display of the status bar, cursor (Windows), screen updating and
  Esc handling for a long operation. It snapshots all five at `ProgressBegin`
  and restores them in reverse order at `ProgressEnd`; calculation, events,
  alerts and selection stay caller-owned. It refuses a second session, turns Esc
  into a cancel request that stops the next `ProgressUpdate`, and
  `ProgressRecover` restores Excel defaults when a VBA reset has lost the
  snapshot. On Windows, elapsed time uses the performance counter, declared for
  VBA7/`PtrSafe` and for legacy VBA; on macOS it uses `Timer`, corrected for the
  wrap at midnight. `ProgressTests` (12 cases; 79 assertions on Windows, 75 on
  macOS) executes open, update, cancel, close, re-entry, cleanup and recovery,
  with a negative control proving that a broken restoration is detected. The
  suite refuses to start while another caller's session is active, and the
  example ends only the session it began. Only generated `ui-component` projects
  receive the four modules (#87).
- A substantive application reference: a lifecycle whose versioned state lives
  in three hidden workbook-level names of an explicit host (`LifecycleSchema`,
  `LifecycleStatus`, `LifecycleStarts`), so it needs no sheet, window or
  activation and works in workbooks and add-ins alike. `LifecycleStart`
  discovers and validates the stored state before changing anything, then runs
  each schema migration and counts the start; a failed step restores the names
  as found, names the step and reports an incomplete restore. It refuses newer
  or unreadable state, a session that never stopped, a second workbook and
  re-entry; a repeated start and a stop without a session are no-ops.
  `LifecycleRecover` clears an unclean stop, `LifecycleReset` removes the state,
  and `LifecycleWriteStatus` writes to an explicit range only. `LifecycleTests`
  (16 cases, 106 assertions) runs on temporary workbooks: startup, repeat,
  shutdown, upgrade from schema 1, current-schema no-op, rollback mid-migration
  and mid-upgrade, re-entry, ownership, recovery, reset and explicit targets,
  with negative controls proving that an open host, a leaked session and
  unrecoverable state are detected; it refuses to start while a session, such as
  `ThisWorkbook`'s, is running. `LifecycleExample` is the end-to-end smoke and
  stops only the session it started. `docs/RELEASE_EVIDENCE.md` maps the
  application profile's required checks to these entry points; a source-only
  release still records `packaging`, stating that nothing is distributed. Only
  generated `application` projects receive the four modules (#88).

### Changed

- The `help wanted`, `question` and `wontfix` label descriptions no longer name
  a maintainer in the third person; the catalogue ships to team and
  organization repositories too. They now read "External investigation,
  implementation, validation, or review is welcome", "Needs further information
  or a decision before work can continue" and "Will not be implemented or
  continued"; colours are unchanged. Existing repositories take the new
  descriptions at their next trusted label synchronization (#162).
- The guarded provisioner names its baseline rulesets **Default branch
  protection** and **Version tag protection** instead of "Template default
  branch" / "Template version tags", which read wrongly inside generated
  projects. Coverage is judged by content, so repositories provisioned under the
  legacy names keep them with no duplicate proposed, and a weakened ruleset
  under either name still blocks for review (#142).
- The External documentation links workflow now fails only on an actionable
  outcome: a missing public page, a policy-blocked URL, a redirect or
  persistent transport failure, an exceeded link limit, or invalid or expired
  policy. Access-restricted, restricted-historical and pending-publication
  links no longer fail the run on their own; they are counted as
  `restricted_observations`, listed in the report, raised as a warning
  annotation, and still never counted as reachable. Previously every run was
  red by design, so a genuine defect was indistinguishable from the standing
  restricted set (#139).
- Removed the two temporary `pending-publication` classifications for the
  v1.2.1 comparison links now that the tag is published; both links again
  receive the normal anonymous external-link check (#138).
- The enforced McCabe complexity ceiling for maintained Python tooling is now
  15 instead of 20. The 18 functions above 15 were split along their existing
  responsibilities (validation stages, table-driven self-test cases, per-rule
  helpers) with no change to findings, exit codes or report schemas; the
  maximum is now 15, and functions above 10 fell from 49 to 31. The hosted Ruff
  step now proves the ceiling on every run: a synthetic complexity-15 function
  must pass and one at 16 must be rejected. The checker-development contract
  pins the configured value and that probe (#92).
- All maintained Python tooling, tests included, now passes `mypy --strict`.
  `pyproject.toml` sets `strict = true` for the whole `tools/` tree in place of
  the `_gatelib`-only override, with no per-module relaxations, ignored errors
  or `# type: ignore` comments. The 466 strict errors were fixed at their
  source: typed network and fixture seams, validators that return the value they
  check, one shared typed registry for the semantic policy cases, and tests that
  patch modules by dotted path instead of through a tool's imports. The hosted
  mypy step now proves strictness on every run (an unannotated probe must be
  rejected), and the checker-development contract rejects any configuration
  that weakens it (#93).
- Module boundaries in the maintained Python tooling are now enforced rather
  than advisory. Intentional cross-module sharing uses public names owned by
  the provider:
  - `check_repo.markdown_destinations` and its fixture interface
    `write_fixture` / `initialize_fixture` / `run_git`;
  - the initializer's `copy_fixture` / `fixture_arguments` / `build_changes` /
    `apply_changes`.

  Cross-module uses of `_private` members fell from 68 (21 members) to 4, all
  in reviewed parser unit tests. The checker-development contract
  rejects any new private coupling outside test modules unless it has a
  reviewed allow-list entry. It also rejects import cycles and any sibling
  import in `check_repo.py`. Every maintained CLI now has exactly one
  architectural class (`run-gate`, `specialized-gate`, `utility`,
  `test-runner` or `canonical`). `_release_closeout.py` moved onto the shared
  `run_gate` runner; its console, JSON, summary and exit codes are unchanged
  (#91).
- Refreshed the pinned GitHub Actions to the commits reviewed on `main`:
  `github/codeql-action` v4.39.1 and then v4.39.3 (all of `init`, `analyze`
  and `upload-sarif` together), `ossf/scorecard-action` v2.5.0,
  `actions/setup-python` v7.1.0 and `actions/upload-artifact` v7.0.2. The
  minimal-tier `static-checks.yml` variant carries the same pins, so
  generated minimal projects start current (#147, #148, #149, #150, #151,
  #152, #156).

### Fixed

- *Release closeout* accepts a generated project's first release. The
  CHANGELOG procedure links the initial release straight to its tag, but the
  workflow and `_release_closeout.py` required a `compare/<previous>...<tag>`
  link, so the closeout of every first release failed. With no earlier
  version released, the tag link is now accepted and the comparison is
  skipped; with an earlier release it is still rejected. Found by the v1.3.0
  clean-room maintainer pilot (#191).
- A repository that adopts the reusable workflow no longer fails its
  documentation contracts. Replacing the `repository-integrity` job with a
  job-level call removed the job that the registered `Repository integrity`
  reference names. `check_documentation.py` now accepts, in its place, a call
  pinned to a full commit SHA to the same workflow in the upstream template
  recorded as `template_contract.source`, which defines that job; other
  providers, floating refs and other workflow paths still fail. The
  consumer fixture generator annotates interface `1.0.1` and keeps the caller
  concurrency group that deadlocked under `1.0.0` (#186).
- A progress session could leave the text `FALSE` in the status bar. Some
  Excel builds, among them 16.0.20430 on Windows, read a status bar Excel owns
  back as the String `"FALSE"` instead of the Boolean `False`;
  `ProgressBegin` saved that text and `ProgressEnd` wrote it back.
  `ProgressCore.NormalizeStatusBar` now keeps both as Excel's bar, the
  snapshot and `ProgressTests` read the bar through it, and four assertions
  cover it (83 on Windows, 79 on macOS). Found by the first Excel
  certification of the ui-component reference (#177).
- Label pruning no longer deletes labels in use. With `"prune": true`, the
  label synchronization deleted every live label outside the resolved selection,
  removing it from every issue and pull request, closed ones included, with no
  undo. Before applying any change, reconciliation now checks each label it would
  delete against all issues and pull requests, open and closed, and stops with
  nothing applied if one is in use, naming it and saying to remove it, add it to
  an overlay or set `"prune": false`. A name with a comma, which the labels filter
  cannot take, is found by reading every item page by page (at most 100 pages of
  100); a malformed page or the page limit fails. Plans and dry runs make no such
  query. The reconcile job gains `pull-requests: read`, without which the issues
  API omits pull requests. The design follows `danielep71/MyTemplate`, recorded in
  `docs/DESIGN_PROVENANCE.md` (#157).
- Live label reconciliation runs only on the default branch. The reconcile job
  of *Sync issue labels* ran for any non-pull-request event, so a manual
  dispatch on a feature or release branch rewrote the live labels from that
  branch's manifest and profile. It now also requires the default branch; a
  dispatch elsewhere runs the read-only validation job instead, which now
  covers every run that does not reconcile. `test_workflow_validation.py`
  holds both job conditions as a contract. The design follows `danielep71/MyTemplate`,
  recorded in `docs/DESIGN_PROVENANCE.md` (#158).
- The label synchronization and drift summaries no longer break on backticks
  or carriage returns. Values were wrapped in single backticks with only `\n`
  and `|` handled, so a backtick in a label name closed the code span and a
  `\r` in a colour, description or API error, which the API can return, split
  a table row. Every name, colour, path, mode and error now goes through one
  helper whose delimiter is one backtick longer than the longest backtick run,
  padded at an edge backtick or space, with all line breaks turned into spaces
  and, in a table cell, pipes escaped. The design follows
  `danielep71/MyTemplate`, recorded in `docs/DESIGN_PROVENANCE.md` (#159).
- The label synchronization and drift scripts honour `GITHUB_API_URL`. They
  built every request on the fixed `https://api.github.com`, so on GitHub
  Enterprise Server or a data-residency host both workflows called the wrong
  API. An empty or unset value still means github.com, and a trailing slash
  is dropped. The design follows `danielep71/MyTemplate`, recorded in
  `docs/DESIGN_PROVENANCE.md` (#160).
- The local-link rule of `check_repo.py` missed broken badge targets. It read
  only the image of a badge, an image wrapped in a link, and it trimmed
  the leading hyphen GitHub gives a heading that starts with an emoji. It now
  reads the outer target and computes anchors as GitHub does; two broken badge
  anchors in `PILOT_CERTIFICATION.md` and `RELEASE_EVIDENCE.md` are corrected
  and two self-test fixtures cover both cases. The external-link checker shares
  the extractor, so badge targets are now probed too.
- The portable gate's structural `PtrSafe` check treated the `#Else` of an
  `#If ... #ElseIf VBA7 ... #Else` chain as reachable under VBA7, which
  flagged legacy-only declarations. The `#Else` now counts as VBA7-reachable
  only when no branch of the chain claimed VBA7 (#87).
- The conditional-compilation gate models Office for Mac as `vba7-mac64`
  (`Mac` and `VBA7` true, `Win32` and `Win64` false). `Mac` was previously
  rejected as an unknown symbol (#86).
- *Static repository checks* hardening. The documentation-contract step had
  no `id` or `continue-on-error`, so its failure skipped every later gate
  without naming the cause; it now reports through the final enforcement list
  like the other gates. The quality-tool install now fails when the installed
  Ruff or mypy differs from `RUFF_VERSION` or `MYPY_VERSION`, which were
  declared but never compared. `template-contract.md` joins the job summary,
  and the template test logs are uploaded. `test_verification_depth.py`,
  kept by full-tier projects but run by no workflow they keep, now runs in the
  release-integrity step. `labels-sync.yml` checkouts no longer persist
  credentials, and both its jobs have a timeout.
- `required_paths` omitted gates and workflows that generated projects run:
  CodeQL, Scorecard and closeout workflows, the jump, conditional, public-API,
  whitespace, local-action and release-semantics gates, the release closeout
  and certification tools, and the quality-tool lock. They are now required
  (the minimal tier still drops what it removes). The coverage and portfolio
  locks, used only by template workflows, are now template-only.
- The Scorecard publication contract that generated projects run
  (`tools/test_workflow_validation.py`) accepted flow-style or quoted `env` and
  `defaults` keys, such as `env: {FOO: bar}`. A stricter copy existed only in
  the template-only test module, which duplicated the whole validator and had
  drifted. The retained validator now rejects those forms and escaped quoted
  keys. The template module keeps only its unit tests, run against the retained
  code; the static workflow now runs them as tests, and the coverage job no
  longer runs a `unittest discover` that found 0 tests.
- The reusable *Static repository checks* workflow set its concurrency group
  from `github.workflow`, which in a called workflow is the caller's name. A
  caller that kept the documented concurrency therefore shared the group and was
  cancelled as a caller/callee deadlock. The group is now job-level and named
  for the job. The published interface `1.0.0` pin still has the old group, so
  the adoption guide now tells its callers to rename theirs. The provisioner
  also required the literal check name `Repository integrity`, while a caller
  emits `<caller job> / Repository integrity`; it now accepts either, and the
  adoption guide says to record the emitted name in `provisioning-policy.json`.
- CodeQL analyzed a fixed Python and JavaScript/TypeScript matrix. The minimal
  tier removes the label scripts, the template's only JavaScript, and CodeQL
  fails a language with no source, so every minimal-tier analysis would fail.
  The eligibility job now selects the languages from the tracked files, both
  analysis jobs use that list and skip when it is empty, and both receive
  `actions: read`, which CodeQL needs in a private repository. `check_repo.py`
  now also treats `github.event_name != 'pull_request' && …` as excluding pull
  requests; a condition containing `|` is still not trusted.
- `check_repo.py` reports issue-form evidence fields that must be mandatory in
  a fixed, sorted order. They were visited in set order, so with more than one
  such finding the report order changed with Python's hash seed (#92).
- The guarded provisioner's first plan for a repository created with **Use this
  template** no longer stops without explanation: GitHub enables Wikis and
  Projects on every new repository while the baseline policy disables both. The
  *Configure GitHub* guide and `docs/PROVISIONING.md` now tell maintainers to
  turn both off in Settings before planning, and the blocker names that remedy.
  A fixture now starts from GitHub's real new-repository defaults. Found by the
  v1.2.1 clean-room maintainer journey (#140).
- The pull-request template's *Related issues* lines are no longer inside a code
  block, where GitHub ignores closing keywords; a pull request that follows the
  template now links and closes its issues on merge (#144).
- The *Published wiki observations* workflow compares the published wiki with
  the source commit it records in `Wiki-Source.json`, instead of with the
  current default branch. Every commit merged after a publication was reported
  as drift, so all scheduled runs failed. It now fails for an unavailable wiki,
  a missing or invalid source record, a recorded source that is not on the
  default branch, a byte mismatch with that source, or a publication older than
  the latest release tag (`STALE`). Being ahead of the published source between
  releases is reported as a notice.

### Security

- The external-link client sets TLS 1.2 as an explicit minimum protocol
  version instead of relying on Python/OpenSSL defaults, keeping the default
  context's certificate and hostname verification and the checked-IP
  connection. The floor only raises: a system default that is already
  stronger, such as TLS 1.3, is kept rather than lowered to 1.2. The context
  is configured locally before it is stored on the connection, so CodeQL
  recognizes the floor: with the floor set through the attribute, CodeQL
  2.27.3 `security-extended` still reported `py/insecure-protocol`; it now
  reports no findings. Generated projects inherit the change. CodeQL first
  reported the implicit floor in an adopter (#131).
- The initializer no longer carries group/world-writable or
  setuid/setgid/sticky bits from a file it replaces into the rewritten file.
  New files are `0644`; replaced files keep their executable and owner-only
  bits. Files it does not write, and rollback, are unchanged. CodeQL
  `security-extended` reported the verbatim mode copy in an adopter (#132).

### Documentation

- The *Create the repository* guide and `docs/INITIALIZATION.md` now say that
  the first *Static repository checks* run of a new repository fails at
  *Release semantics* on the uninitialized template copy, and that the
  initialized setup branch is the first meaningful result (#141).
- The Code of Conduct states that Contributor Covenant 2.1 is kept
  deliberately. The canonical-template release certification gains a step:
  when the called *Static repository checks* workflow changed since the last
  published interface pin, the next interface revision is published before the
  final candidate is frozen, pinned to an earlier provider commit whose called
  workflow the candidate keeps unchanged. For this release that is `1.0.1`,
  which carries the job-level concurrency fix.
- Reusable-workflow interface `1.0.1` is published by commit SHA
  `a3facfd44ecfc896ca173266c48ba90049d889d4` after all three hosted consumer
  fixtures and the negative controls passed (#23). The adoption guide lists
  it next to `1.0.0` and says that moving a pin to it also brings the
  caller's gate scripts, tests, policy files and quality configuration to the
  v1.3.0 template in the same pull request.

## [1.2.1] - 2026-09-28

### Added

- Added a generated-profile CI matrix that creates a fresh library, UI-component and application repository, each with and without the preview, and in each one proves the generated tree is self-contained, inspects the rendered pull-request template, and runs the retained tests and quality gates. A generated repository that passes initialization and the repository gate but fails its own inherited CI is now caught in the template.

### Changed

- Added pinned CodeQL analysis for maintained Python/JavaScript, weekly GitHub Actions update proposals through Dependabot, and trusted-context OpenSSF Scorecard publication; pull-request CodeQL now runs as a separate read-only, non-publishing analysis path and `pull_request_target` remains prohibited by repository validation.
- Hash-locked the hosted CPython 3.10 quality/coverage/portfolio installs to reviewed wheel SHA-256 digests with `--only-binary=:all: --require-hashes`, while retaining cross-platform local version pins and mirror checks.
- Refreshed all canonical `github/codeql-action` occurrences (`init`, `analyze` and `upload-sarif`) together from v4.38.0 to the official v4.38.2 commit `2892aa5e19bbd11bc0cff5427e3b750a04d9e3c2`, which adds experimental per-language bundle support and the CodeQL 2.27.1 bundle without changing this repository's CodeQL permissions, triggers, query set, or analysis categories. CodeQL Action proposals are grouped in Dependabot because the action rejects a mixed release, so per-path proposals could not pass individually; generated projects inherit the grouping.
- Added reproducible maintainer Python coverage with subprocess measurement, a 95% statement floor, and focused behavioral failure-path fixtures for release, template-contract, Wiki, initializer, closeout, and reusable-workflow tooling.
- Added a read-only post-release closeout workflow that binds the annotated tag, tag-triggered CI, GitHub Release state, candidate-bound asset policy, comparison range, actual milestone membership, Wiki read-back, and provider-generated source archive observations to one certified SHA; uploaded assets remain distinct from GitHub source archives.
- Defined changelog release dates as the reviewed release-section cut/freeze date rather than tag or publication timestamps. Release-semantic evidence now names that meaning explicitly, accepts same-day releases, and rejects backward cut/freeze-date ordering without relying on wall-clock or provider timestamps.
- Made provenance-record signature mode an explicit release-policy selector. Contract 1.2.0 candidates now fail closed when the selector is missing or unsupported, or when the committed provenance trust policy attempts to use a different mode; Git-tag signing remains a separate control.
- Added a reproducible local validation environment for template maintainers: `tools/requirements-dev.txt` pins the Python tooling to the versions hosted CI installs, and `tools/dev_check.sh` runs the locally reproducible gates in the hosted order. It fails when a pin no longer mirrors the workflow that owns it or when an installed version does not match the pin, and it reports coverage, Excel evidence, live GitHub state and — unless `actionlint` is on `PATH` — workflow validation as skipped rather than passed.
- Replaced the disposable per-task workflow pattern with `.github/workflows/maintenance.yml`, one permanent dispatch-only home for maintenance tasks that must run in the pinned environment and commit their result. The task list is a closed `choice` passed to the shell through `env`, write scope is granted on the job rather than the workflow, the result is validated before it is committed, and a task that changes nothing exits without an empty commit. Both files are template-only and are removed from generated projects by initialization.
- Added canonical-template release-history validation from the previous release tag to the candidate SHA. Unapproved merge commits and duplicate commit subjects now block release semantics; base-tag/SHA-scoped reviewed exceptions remain auditable, while v1.2.0 merge ancestry is preserved as historical evidence and generated projects do not inherit this policy.
- Made inherited CodeQL and OpenSSF Scorecard workflows visibility-aware. CodeQL runs on public repositories, and on private ones only after a recorded eligibility job when `ENABLE_PRIVATE_CODEQL` is `true`; every Scorecard job requires a public repository, so a private generated project never attempts publication.
- Separated restricted-historical and pending-publication external-link observations from deterministic public-page defects. Each classification is scoped to the SHA-256 of one exact URL, carries a reason and an expiry, is redacted in reports, is never probed with credentials, and remains explicitly non-green.

### Fixed

- Harden workflow-policy recognition so scalar and simple flow-mapping pull-request triggers and flow-mapping write permissions cannot bypass the documented read-only and prohibited-trigger controls.
- Apply external-link URL policy before historical or pending-publication classifications, and render the same five aggregate outcome counts in JSON and Markdown, including access-restricted links.
- Report active release-history exceptions whose base tag no longer matches the candidate's current previous-release tag, while preserving durable prior-release ancestry only as descriptive historical evidence.
- Removed the obsolete development-only duplicate-history exception after the v1.2.1 release branch was squash-integrated, so release semantics evaluate only commits that remain in the canonical mainline release range.
- Revalidate required certification evidence roles and manifest record structure during independent bundle verification, so a self-consistent but incomplete durable bundle cannot pass post-publication closeout.
- Sign the canonical durable certification ZIP with a detached OpenSSH signature bound to the current trusted GitHub signing-key registry and verify that signature again from downloaded GitHub Release assets.
- Make release closeout expectation-aware for deliberately non-latest releases and first prereleases, capture every page of GitHub comparison commits, and render the latest-release control consistently with the configured expectation.
- Keep the canonical template README presentation live by using real CodeQL, OpenSSF Scorecard and social-preview URLs while preserving deterministic repository and preview retargeting during initialization.
- Split the README's aggregate open-issue badge into live P1, P2 and P3 issue badges that link directly to the corresponding open-priority queues.
- Update the OpenSSF Scorecard badge and viewer links to the current official `api.scorecard.dev` and `scorecard.dev` endpoints, and approve both domains in the external-link policy so the badge is observed rather than policy-blocked.
- Make Scorecard publication fail closed: keep OpenSSF-forbidden global/job environment settings out of the publishing path, verify the exact-SHA public API record after the Action completes, validate the actual badge SVG so error badges such as `invalid repo path` cannot pass silently, and use Git file enumeration so file-based Scorecard checks see the reviewed repository tree.
- Reject flow-style environment/default declarations in Scorecard publication policy and bind `file_mode: git` to the actual Scorecard step input, not comments or other steps. Unsupported input layouts fail closed.
- Parse public badge evidence as an SVG-rooted XML document and reject malformed XML, HTML containing SVG, and DOCTYPE declarations before accepting publication.
- Make retained README presentation tests pass in generated repositories instead of assuming the canonical template's presentation.
- Stop generated projects inheriting test modules that import template-maintainer tools initialization deletes; template-only variants are now stripped, so the generated tree is self-contained.
- Render the pull-request template's project identity and profile during initialization and reject retained legacy setup fields, so a generated repository no longer ships a template that asks to be customized before its first pull request.
- Make the documented generated-project and canonical SSH-signed tag-publication command blocks stop at the first failed step, so a failed pre-tag validation can no longer be followed by tag creation and push.
- Correct retained documentation for initialized projects: separate template-mode from generated-mode self-test behavior, qualify instructions that name deleted maintainer tools or absent workflows, replace pending-contract wording with the published baseline, name the provenance-record, Git-tag and certification-bundle signature scopes, and describe server-side protection as a verified prerequisite rather than an enforced control.
- Align release-closeout documentation with the partitioning of certification assets from product assets.

## [1.2.0] - 2026-09-10

### Added

- Added a discovered CLI self-test interface audit with explicit alternative-suite exclusions and negative controls for missing or stale declarations. Documentation and wiki gates retain their dedicated offline suites; runner ownership remains independently enforced.
- Added reviewed wiki source for the complete new-repository journey, a checked file/directory inventory with actual initializer lifecycle, and deterministic navigation/export/read-back tooling. Offline source checks remain separate from weekly/manual published-wiki observations; publication and pilot evidence are tracked independently from source preparation.
- Added deterministic documentation command/reference drift checks and a separate weekly/manual external-link workflow with bounded retries, redirects, timeouts and concurrency. Versioned domain approvals and expiring exceptions distinguish missing pages, transient failures and restricted access; reports omit raw URLs and query tokens.
- Added an optional Windows/Excel job interface and shared manual evidence schema, with exact-source/log bindings, environment and trust records, explicit expected-error results, and distinct import, compile, test, cleanup and unavailable outcomes. The validator does not execute Office.
- Added contract 1.2.0 release provenance: complete staged-payload checks, source/workflow/build-environment records, and optional SSH signature verification using committed trust policy. Source-only releases remain valid without binary artifacts.
- Added optional versioned provisioning policy and a template-maintenance provisioner that defaults to a read-only exact-state plan. Explicit apply requires the approved plan digest, initialized target SHA, trusted credentials and a durable journal; source changes, stale plans and partial writes cannot be reported as verified. Extra topics/labels and stronger rules are preserved, with simulated coverage for all three profiles and no live portfolio mutations.
- Added timestamped portfolio quality/conformance reports with explicit freshness, exact-SHA required workflow observations, branch/tag protection, published-release evidence and attributed specialist scores. Missing adoption and inaccessible evidence remain visible; popularity never contributes to quality, and publication never implies certification. Existing portfolio repositories remain read-only.
- Added a GET-only portfolio snapshot collector and deterministic structural drift evaluator. Adopted contract versions select required controls; missing adoption remains `ADOPT`, inaccessible evidence remains `UNVERIFIED`, and `DEFER` or profile exceptions cannot erase universal findings. Documented local specialist controls remain separate from generic compliance. Synthetic hosted fixtures exercise all three profiles without modifying portfolio repositories.
- Defined controlled dependency updates for Actions, reusable workflows, validation tools and execution runtimes. The policy requires manual monitoring and approval, verified source/release evidence, explicit trust-boundary review, exact candidate tests and a recorded rollback target; the PR template carries the evidence block. Existing dependency versions are unchanged, and no automatic updater or merge workflow is installed.
- Exposed the existing static checks as reusable workflow interface v1, with an optional generated-profile assertion and exact checked-commit output. Consumers pin workflow orchestration by full commit SHA while retaining their reviewed local gate scripts and specialist jobs. Added reproducible consumer fixtures and compatibility, deprecation and rollback guidance in `docs/REUSABLE_WORKFLOWS.md`.
- Versioned the template contract independently from the generated project's product version. `.github/repository-profile.json` now records `template_contract` with the adopted contract version and the template repository that published it; `VERSION` continues to describe only the project, and changing it never rewrites the adopted baseline. `docs/TEMPLATE_CONTRACT.md` is the authority for the contract's SemVer policy and carries migration notes for every supported version, classified as breaking, required, optional or not applicable.
- Added `tools/check_template_contract.py`, the focused gate owning the contract's semantics. It resolves the rule set registered for the *recorded* version, so a repository is evaluated against the contract it adopted rather than the newest one; rejects unsupported or non-canonical versions with a message naming the supported set; requires migration notes for every supported version; and enforces the source invariants — a template publishes its own contract, a generated repository names the template it adopted and never itself. Initialization now records the adopted contract and the initializer self-test proves it survives generation unchanged for all three profiles.

### Changed

- Retained the canonical template's live external-link observation, complete clean-room maintainer journey, exact-source Wiki publication/read-back, and browser navigation review as explicit pre-tag release blockers in the maintained release authority.
- Reconciled the documentation and source comments against the v1.2.0 candidate: clarified initialization commit/no-op order, advisory Python line length, runner ownership, historical pilot scope, token permissions, parser behavior and complete Wiki publication. Improved directory-guide presentation and removed a personal portfolio-size assumption.
- Applied the maintainer's VBA house style to all four starter modules: ordered module banners, procedure contracts, aligned declarations with inline annotations, and explanatory comments beneath execution-phase banners and before key steps. Added `docs/VBA_HOUSE_STYLE.md` as the reusable presentation reference. Executable statements, public API, error contracts and regression output are preserved.
- Consolidated the focused-gate CLI orchestration that was provably identical across gates into the typed `run_gate` runner in `tools/_gatelib.py`: `--self-test` dispatch, canonical JSON serialization, Markdown summary writing, console output and the pass/findings/could-not-complete exit mapping. The initial eight consumers were extended by the later v1.2.0 gates; `checker_development.py` records the complete consumer/exclusion registry. `check_repo.py` remains a self-contained single file that never imports the helper. Each gate keeps its own semantic rules, fixtures, report schema, Markdown renderer and operational-exception tuple, so no gate's exception handling was widened and programming errors still raise instead of being reported as an operational exit.
- Extended the checker-development contract to own the shared-runner boundary: every tool defining a top-level `main` must be a declared `run_gate` consumer or a documented exclusion, no tool may redefine the shared helpers locally, and sixteen independent unit tests exercise the runner's CLI flags, defaults and `--help`, self-test dispatch, both self-test diagnostic prefixes, pass/fail/operational exits, deterministic evidence, report-write failures and exception propagation.

### Fixed

- Recognize chained CLI guard comparisons while preserving negation and rejecting contradictory or literal-false chains.
- Preserve Boolean guard polarity in CLI discovery so import-only and impossible branches do not trigger the self-test interface audit.
- Discover executable CLI guards independently of entry-function names in the self-test interface audit, including module-qualified calls and unittest scripts.
- Initialized projects may customize or remove README badges without failing
  initializer self-tests; default badge URLs are checked only in fresh template fixtures.
- The public template README now uses working repository badge URLs; initialization
  retargets the status, release and issue badges and links to the generated repository.
- Distinguish local reusable-workflow job calls from local action steps, and require tracked workflow files.
- Ignore quoted VBA text when checking jump targets, while retaining checks for executable jumps on the same line.
- Validate public API declarations across the supported conditional-compilation environments; accept mutually exclusive variants and require every distinct signature in the manifest.
- Restore bounded exponential retry delays in label synchronization and drift checks when `Retry-After` is absent or empty.
- Run the checker-development contract and the label-drift and label-validation fixtures on `release/**` pull requests, and run the checker-development contract on `release/**` pushes, so milestone work developed on a release branch is gated by the same hosted checks as `main`.
- Keep automatic live label reconciliation on trusted path-filtered pushes to `main`; manual dispatch remains an explicit live path. Label-drift detection uses scheduled/manual live reads and offline-only pull-request fixtures. Release-branch pushes alone do not mutate labels.

## [1.1.0] - 2026-09-05

### Added

- Added committed-candidate whitespace validation with explicit commit-range,
  root-commit, staged, unstaged, and committed-versus-working-tree fixtures.
- Added procedure-scoped VBA jump validation and nested conditional-compilation
  validation across the supported VBA6/VBA7 and Win32/Win64 environments.
- Added complete public-API extraction with normalized signature records,
  paired-property handling, collision detection, and strict explicit visibility.
- Added repository-local GitHub Action containment, tracked-state, metadata, and
  entrypoint validation alongside the pinned authoritative workflow parser.
- Added strict release-semantics validation for SemVer precedence, prerelease
  identifiers, changelog ordering, Gregorian dates, VERSION agreement, and
  comparison-link policy.
- Added deterministic semantic policy-branch assurance proving every canonical
  blocking finding site is exercised; the v1.1.0 branch baseline covers 175/175
  production finding sites.
- Added an independent checker-development contract that preserves
  `tools/check_repo.py` as a single-file, standard-library-only distributable
  while testing parser/reporting boundaries, CLI behavior, canonical check order,
  and artifact identity.
- Added read-only live issue-label drift detection with deterministic
  create/update/delete evidence, canonical-plan cross-checking, scheduled/manual
  monitoring, and retained JSON/Markdown evidence without a mutation path.
- Added an explicit Python 3.10 tooling baseline with pinned Ruff and mypy checks
  in the hosted repository-integrity workflow, including retained lint/type
  evidence and fail-closed terminal enforcement.

### Changed

- Extended the hosted repository-integrity gate so focused hardening checks have
  deterministic self-tests, exact-candidate evidence, artifact retention, and
  fail-closed terminal enforcement.
- Consolidated documentation around one authoritative owner per evolving
  contract. The root README is now a shorter first-use/navigation surface while
  installation, contribution, security, conduct, release, initialization,
  repository structure, checker development, and release evidence remain in
  their specialized maintained documents.
- Required generated repositories to retain the read-only label-drift control in
  addition to the existing trusted label-reconciliation workflow.
- Removed the completed temporary implementation plan and redirected durable
  governance references to maintained contracts and historical evidence.

### Fixed

- Disarmed the regression runner's procedure-level error handler before cleanup
  and summary reporting so a cleanup/reporting fault cannot re-enter `CleanExit`
  indefinitely through `RunFailed`.
- Made regression cleanup evidence substantive by comparing the relevant Excel
  application state with the pre-run snapshot rather than merely re-reading an
  immediately cleared re-entry flag.
- Consolidated duplicated focused-gate Git, report-output, tracked-file, and
  common CLI mechanics into the private standard-library-only `tools/_gatelib.py`,
  while keeping `tools/check_repo.py` explicitly self-contained.
- Removed residual unused imports exposed by the enforced Ruff baseline.
- Reduced Python checker complexity under a permanently enforced McCabe ceiling
  of 20 and normalized the VBA public-API checker so no style exception remains.
- Hardened stdlib XML validation with a bounded input size and fail-closed
  rejection of DTD/entity declarations before parsing.
- Split template-maintainer checker-development and semantic policy-coverage
  tooling from the operational tool payload retained by generated repositories.

### Compatibility

- The neutral starter VBA public API and profile architecture are unchanged from
  v1.0.0. The release hardens repository governance, validation, documentation,
  and automation without intentionally changing the starter consumer contract.

## [1.0.0] - 2026-09-04

### Added

- Added a dependency-free release-integrity gate, versioned profile policy,
  external evidence contract, SHA-256 asset-manifest validation, annotated-tag
  verification, and deterministic positive and negative fixtures for generated
  projects and the canonical template itself.
- Added a classified double-brace token schema and deterministic,
  dry-run-first repository initializer with atomic validation and all-profile
  fixtures.
- Added a profile-driven, dependency-free repository-quality gate with
  deterministic JSON and Markdown evidence plus positive and degraded self-tests.
- Added the canonical root README with profile selection, generated-repository
  initialization, structure, source policy and quality boundaries.
- Added a neutral, importable VBA façade/core starter, a fixed public API
  manifest, a state-safe example, and a deterministic four-case regression
  harness with equality, tolerance, expected-error, environment, completeness,
  and cleanup reporting.
- Added per-profile substantive VBA contracts and full-tree fixtures proving
  that README-only trees or missing façade/core/test components fail while
  optional example removal remains valid.
- Added structured bug, feature and documentation forms, private security
  routing, a post-creation provisioning checklist and static form fixtures.
- Added content-pinned authoritative GitHub Actions validation with positive,
  malformed-YAML, duplicate-schema and local-action fixtures, plus direct XML
  and YAML branches in the portable checker self-test.

### Changed

- Renamed the canonical repository to `EXCEL-VBA-PROJECT-TEMPLATE` and aligned
  its profile identity, security route, evidence links and template-identity
  rejection rule with the new URL.
- Replaced the progress-oriented implementation plan with an exact-snapshot code
  review, weighted template-readiness score, P1/P2/P3 finding register and
  findings-driven certification sequence.
- Rebuilt the canonical README from a seven-repository benchmark, combining a
  premium identity block, quick navigation, profile-aware initialization,
  architecture, assurance boundaries, recovery, security and release guidance.
- Upgraded the canonical static-check workflow with bounded execution,
  non-persistent checkout credentials, deterministic JSON and Markdown
  artifacts, rerun-safe evidence names and an explicit terminal verdict.
- Made profile and domain label selection a versioned repository policy that
  both the checker and trusted reconciliation workflow validate and consume.

[Unreleased]: https://github.com/danielep71/EXCEL-VBA-PROJECT-TEMPLATE/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/danielep71/EXCEL-VBA-PROJECT-TEMPLATE/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/danielep71/EXCEL-VBA-PROJECT-TEMPLATE/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/danielep71/EXCEL-VBA-PROJECT-TEMPLATE/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/danielep71/EXCEL-VBA-PROJECT-TEMPLATE/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/danielep71/EXCEL-VBA-PROJECT-TEMPLATE/releases/tag/v1.0.0

---

<!--
Release procedure:
1. Move applicable Unreleased entries under ## [X.Y.Z] - YYYY-MM-DD using the release-section cut/freeze date.
2. Remove empty categories.
3. Set [Unreleased] to compare the new latest tag to HEAD.
4. For the initial release, link directly to its release tag. For every later
   release, compare the preceding tag to the new release tag.
5. Recreate an empty Unreleased section at the top.
-->
