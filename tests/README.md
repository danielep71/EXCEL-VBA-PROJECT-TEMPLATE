# 🧪 Tests and Evidence

`tests/` is the canonical home for all verification source and stable test data.

Use subdirectories only when they contain real material:

| Location | Contents |
| --- | --- |
| `tests/modules/` | Exported VBA regression modules and release-certification entry points |
| `tests/fixtures/` | Deterministic inputs, manifests, and reusable test workbooks |
| `tests/expected/` | Reviewed expected outputs or golden files |

Office files are ignored and rejected by default. To commit a test workbook, add
its exact path to `allowed_office_binary_globs` in
`.github/repository-profile.json` and a matching `!/tests/fixtures/...`
exception to `.gitignore`, in the same reviewed change.

## Neutral regression harness

Import `modules/TestLog.bas`, then `modules/ProjectTests.bas`, after
`ProjectCore` and `ProjectFacade`; compile the VBA project and run
`ProjectTests.RunProjectTests`. `TestLog.Say` is the print routine of every
test module: it writes to the Immediate window and, while a certification log
is open, to that suite's log file as well. Examples keep `Debug.Print`, so they
need no test module. The baseline executes four deterministic cases and six
assertions covering exact equality, tolerance, the public expected-error
contract, and repeatability. It reports environment, case/assertion/failure
counts, completeness, and cleanup to the Immediate window.
<!-- template:tier:full:start -->
The one-command certification in
[`docs/EXCEL_EVIDENCE.md`](../docs/EXCEL_EVIDENCE.md) opens those logs.
<!-- template:tier:full:end -->

Success ends with:

```text
RESULT=PASS; completeness=COMPLETE; cases=4; assertions=6; failures=0; cleanup=PASS
```

<!-- template:profile:library:start -->
The library profile adds `modules/TextTests.bas`. Import it after `TextCore` and
`TextFacade`, then run `TextTests.RunTextTests`. Its 29 cases and 135 assertions
cover every supported `TextFacade` member: normal and boundary behavior, each
documented invalid-argument rule with its number, source and description, the
Windows and macOS path rules, and repeatability. Success ends with:

```text
RESULT=PASS; completeness=COMPLETE; cases=29; assertions=135; failures=0; cleanup=PASS
```
<!-- template:profile:library:end -->

<!-- template:profile:ui-component:start -->
The ui-component profile adds `modules/ProgressTests.bas`. Import it after
`ProgressCore` and `ProgressFacade`, then run `ProgressTests.RunProgressTests`.
Its 14 cases cover begin, update, caller-state restoration, re-entry refusal,
calls without a session, cancellation, every invalid argument, the elapsed-time
seam, the keep-screen-updating option, repeated sessions, recovery, and the
rollback of a begin that fails part-way through taking state. Two negative
controls prove that the restoration check reports a broken property and a
restoration defect injected into the component, naming the property left
unrestored. Cursor checks run on Windows only, so on Windows success ends with:

```text
RESULT=PASS; completeness=COMPLETE; cases=14; assertions=98; failures=0; cleanup=PASS
```

On macOS the expected count is 94 assertions. The status bar flickers while the
suite runs; the suite restores the values it found before cleanup is verified.
End any progress session first: the suite refuses to start
(`RESULT=FAIL_SESSION_ACTIVE`) rather than end a session it did not begin.
<!-- template:profile:ui-component:end -->

<!-- template:profile:application:start -->
The application profile adds `modules/LifecycleTests.bas`. Import it after
`LifecycleCore` and `LifecycleFacade`, then run `LifecycleTests.RunLifecycleTests`
with a workbook active and no lifecycle session running: the suite refuses to
start (`RESULT=FAIL_SESSION_RUNNING`) rather than stop a session another
workbook, such as `ThisWorkbook`, started. Its 19 cases run on temporary
workbooks that the suite closes unsaved: first start, repeated start and stop, restart, migration from
schema 1, the current-schema no-op, refusals before any change, rollback of a
start that fails mid-migration or mid-upgrade followed by a successful retry, a
rollback that cannot restore a name and says so, re-entry refused as busy,
single ownership, recovery after an unclean stop and of a live session, a stop
that cannot record the stop, reset, and a status block written to an explicit
range while another workbook is active. Three negative controls prove that an
open host, a leaked session, corrupt state that recovery cannot repair and a
recovery that claims a repair it did not record are reported. Success ends with:

```text
RESULT=PASS; completeness=COMPLETE; cases=19; assertions=137; failures=0; cleanup=PASS
```
<!-- template:profile:application:end -->

Any assertion, unexpected error, dirty start, incomplete execution, or cleanup
failure is non-passing. The starter's `ProjectTests` changes no Excel state; a
profile suite above changes only the state it names and restores it. Every
suite's cleanup verifies its owned run flag and checks that calculation, display
alerts, events and screen updating match their pre-run values.

<!-- template:tier:full:start -->
The optional [Windows/Excel evidence interface](../docs/EXCEL_EVIDENCE.md)
records this harness output, source identity and host environment with explicit
manual/automated execution. Its validator does not execute Excel.
<!-- template:tier:full:end -->

## Rules

- Test modules are never part of the production import set.
- Name the complete regression and release-certification entry points in `CONTRIBUTING.md` and `RELEASING.md`.
- Keep fixtures synthetic, anonymized, or explicitly redistributable.
- Bind numerical or platform-sensitive evidence to the exact candidate commit and environment.
- Do not commit transient output, logs, caches, or locally generated workbooks; use ignored output directories or workflow artifacts.
- New repositories use `tests/`, not `test/`.

A legacy `test/` directory is legitimate only when an existing public path, build script, or release contract makes migration materially disruptive. Document that exception and never keep both `test/` and `tests/`.

Delete this README only if the real harness and equivalent test documentation make the directory's role equally explicit.
