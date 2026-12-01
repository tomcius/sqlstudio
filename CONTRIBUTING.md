# Contributing

Thanks for contributing to SqlStudio.

This project is independently maintained by dev4fun. Contributions, bug reports,
and feature ideas are handled through the GitHub repository.

## Before You Start

- Use [GitHub Discussions](https://github.com/dante-d4f/sqlstudio/discussions) for questions, design discussion,
  and general feedback.
- Use [GitHub Issues](https://github.com/dante-d4f/sqlstudio/issues) to report bugs or request features.
- Search existing issues and discussions before opening a new one.

## Submitting Changes

1. Fork the repository and create a branch from `develop`.
2. Keep changes focused and clearly scoped.
3. Add or update tests when your change affects behavior.
4. Verify the relevant build and tests pass before submitting.
5. Open a pull request on GitHub against the `develop` branch.

## Native SQL Editor Tests

The Windows runner saves Google Test XML results under
`testing\test-suite\TestResults\<Platform>\<Configuration>\last-test-results.xml`,
including failed runs. To rerun only suites that failed in the previous run:

```powershell
.\testing\test-suite\compile.ps1 -Action test -SkipBuild -RerunFailed
```

This reruns whole suites, including suite setup/teardown failures, not just failed
test cases. A passing previous run does not launch tests. Missing or invalid
reports produce an explicit error. Each execution replaces the previous results;
listing tests leaves them unchanged. Failed-suite names are also saved immediately
to `failed-suites.txt` in the same directory. If a later test crashes or the run
is interrupted before XML is written, `-RerunFailed` uses those recorded failures.
Tests interrupted before reporting a failure cannot be inferred. History is kept
outside the build output so rebuilding does not remove it.
While recording output, the runner preserves colored Google Test status markers:
green for success/progress, red for failures, and yellow for skips.
Use `--gtest_color=no` (or `GTEST_COLOR=no`) to disable these colors.
Do not combine `-RerunFailed` with `--gtest_filter` or `--gtest_list_tests`.
Custom reports save history when using `--gtest_output=xml:<file.xml>`; other
output formats still run using console failure history with a warning. Relative XML
paths are based on `testing\test-suite`. Google Test reports only the last
iteration when repeating tests, so failure history has that same limitation.
Runner regression checks (no build required):
`powershell -NoProfile -File .\testing\test-suite\compile.tests.ps1`.

The Windows native test executable reserves a 16 MiB stack in Debug and Release
for ANTLR's recursive parsing of large SQL fixtures. If the parser tests terminate
with exit code `-1073741571` (`0xC00000FD`, stack overflow), rebuild
`studio.testing.vcxproj` to apply this linker setting before rerunning tests;
`-SkipBuild` keeps the existing executable.

On Windows, run the schema-tree and metadata-fetching unit tests with:

```powershell
.\testing\test-suite\compile.ps1 -Action test -SkipBuild -TestArgs '--gtest_filter=SQL_Editor_FormTest.*:Live_Schema_TreeTest.*'
```

Build the native test executable first when sources have changed. `SQL_Editor_FormTest`
uses an injected metadata session with canned query results: it exercises the real
schema, column, index, trigger and foreign-key processing without connecting to MySQL,
creating databases, loading application runtime XML, or waiting for background work.
It does not cover live connector behavior or the complete SQL editor UI.
The fixture initializes GRT's notification center itself, so the suite can run
alone without another suite initializing the application first. `-SkipBuild`
does not load the Visual Studio build environment when running tests.

For model-document integration tests, use:

```powershell
.\testing\test-suite\compile.ps1 -Action test -SkipBuild -TestArgs '--gtest_filter=SqlStudio_model_document_integration_testsTest.*'
```

These tests require the built application runtime resources. Their fixture and
runtime paths are resolved before model operations can change the working directory,
and the test context creates the output directory for saved models. The model
fixtures used by this suite use the SqlStudio format marker and `studio.*` class
names; this does not add support for opening legacy MySQL Workbench documents.

For diagram undo/redo integration tests, use the same runner with
`--gtest_filter=UndoRedoForDiagramActionsInSqlStudioTest.*`. Each test opens
`testing\test-suite\data\studio\undo_test_model1.mwb` and releases its application
test context afterward. These tests also require the built runtime resources,
but do not require a MySQL connection.
Layer regressions cover moving a populated layer, capturing a stationary figure
by moving a layer underneath it, and deleting a populated layer while retaining
its figures in the root layer. Each operation is checked through undo and redo.

`LowLevelTestsForSqlStudioContextTest.StoredConnectionsTest` creates its own
connection profile and checks save/reload, driver references, ownership, and
connection parameters without connecting to a server or relying on installed
servers. `Tests_for_WB_model_fileTest.Open_file_locking_test` checks the current
lock behavior: a second model emits a warning and stays unopened until the first
model releases its lock.

`GRTInspectorValueTest.*` registers the test struct bindings before loading their
metaclasses, so grouped and ungrouped book inspection work without another suite
initializing them first. `GrtTreeModelBase.CommonTreeModelMethods` checks root,
parent/child and sibling navigation, expansion defaults, node-ID mapping, and
tree-change notifications. The wide-string constructor cases in `Utf8StringTest`
cover all multilingual fixtures plus a supplementary Unicode character.

For SQL-to-model diff/apply tests, use
`--gtest_filter=db_mysql_pluginTest.*`. The suite parses SQL and applies changes
to the `all_objects.mwb` model fixture in memory. It requires the built application
runtime resources, but does not connect to MySQL or execute SQL against a server.

For forward-engineering SQL export tests, use
`--gtest_filter=ForwardEngineerTest.*`. These tests initialize the application
runtime, load SqlStudio model fixtures, and compare generated SQL with the checked-in
expected scripts without connecting to MySQL.
The export target is pinned to MySQL 8.0, matching the expected index-visibility
syntax. Comparisons normalize CRLF to LF but otherwise require exact SQL output.

For offline SQL synchronization regressions, use
`--gtest_filter=db_mysql_plugin_testTest.*`. These tests check generated DDL
operations, routine delimiters, view placeholders, and in-memory model changes.
They require built application runtime resources but no MySQL connection.
The fixture explicitly targets MySQL 8.0.16 so saved application preferences
cannot change version-dependent index-generation expectations.
They no longer execute SQL or reverse-engineer a server, so they do not prove
server acceptance or schema round-trip equivalence.

For SQL parser catalog regressions, use `--gtest_filter=MySqlParserTest.*`.
Fixture SQL is normalized from CRLF to LF before parsing so Git checkout settings
do not affect stored definitions. Catalog comparisons remain exact; SQL-definition
failures report the member path, lengths, and first differing byte instead of SQL.
These tests do not write generated catalog XML into the fixture directories.
`MySQLParserStandaloneTest.ParsingOfSubpartsOfTheMySQLLanguage` checks the
routine and datatype parser entry points, including rejection of unrelated
statements, malformed input, trailing statements, and recovery after errors.

`--gtest_filter=Parser_moduleTest.*` runs offline parser-service tests for DDL,
DML, partitioning, transactions, replication, prepared statements, administration,
and utility statements. They check MySQL 5.7.10 syntax, query classification,
rejection of malformed SQL, and error recovery on a reused parser context.
Structured `parseStatement` results remain covered by the GRANT tests; the
service does not implement structured results for the other statement types.

`--gtest_filter=SQL_code_generationTest.*` runs offline by default. Each test
initializes its own runtime, targeting MySQL 8.0, and checks generated SQL syntax,
schema ordering, omitted schema qualifiers, invalid-collation removal, comment
truncation, or exact expected scripts (normalizing only CRLF to LF).
Model fixtures are loaded directly from `testing\test-suite\data` using
`ModelFile`, without opening UI documents.
To additionally execute exported scripts, set
`SQLSTUDIO_SQL_GENERATION_LIVE_TESTS=1` and configure `DB_HOST`, `DB_PORT`,
`DB_USER`, and `DB_PASSWORD` for an isolated MySQL test server. The flag accepts
only `0` or `1`; connection and execution errors fail tests rather than skip them.
As before, script execution covers the mock model, omitted-schema, schema-order,
and invalid-collation cases; expected-script comparisons remain offline.
This integration mode drops and recreates fixture schemas, including `A`, `B`,
`test_schema`, and `sakila_test`; never point it at a production server.

For SQL editor context-help tests, use `--gtest_filter=SqlEditorHelpTest.*`.
Topic entries use inclusive lower and exclusive upper version bounds. The main
cases target MySQL 8.0.0, with additional checks on both sides of that boundary.

For offline connector-contract tests, use `--gtest_filter=DbcConnectionTest.*`.
An instance-local native driver factory supplies strict Connector/C++ mocks to the
real connection manager. These tests cover option conversion, session startup,
initialization callbacks, connection ownership, wrapper forwarding, and error
propagation without using database environment variables or connecting to MySQL.
They do not verify server transactions, live connection IDs, or KILL behavior.
Keep the test-only connector mock signatures aligned with the bundled interfaces;
methods added by newer connector releases deliberately omit `override`.

`--gtest_filter=DbcGeneralTest.*` also runs offline. It checks ordered statement,
metadata, prepared-statement, and rollback calls through the connection manager
with strict connector mocks. The canned results do not verify MySQL schema,
metadata, or transaction behavior.

`--gtest_filter=DbcMetadataTest.*` runs offline using the same initialized fixture.
It checks catalog result ownership, product and driver metadata, and exception
propagation with strict mocks. `getCatalogs()` is exercised rather than treated as
unimplemented. Real getter values are checked by `DbcMetadataIntegrationTest.*`;
the offline tests do not validate a live connector's metadata.
The six `DbcMetadataIntegrationTest` cases are excluded from default native runs
when `SQLSTUDIO_DBC_LIVE_TESTS` is unset, rather than reported as skipped.
Setting the flag enables their default selection. An explicit `--gtest_filter`
or `GTEST_FILTER` takes precedence over the default exclusion; selecting live
tests without the flag still reports the required opt-in. Listing tests follows
the same selection rules. The live checks are retained, not replaced with mocks.

`--gtest_filter=DbcResultSetTest.*` runs all eight result-set contract tests offline.
Strict mocks check statement/result ownership, prepared-query row access, repeated
queries, ordered transaction calls, and invalid-column exceptions. Canned row
counts do not verify MySQL commit/rollback behavior or native column validation;
those checks remain in `DbcResultSetIntegrationTest.*`. The multistatement check
uses native prepared statements, which reject multiple SQL statements regardless
of the connection manager enabling them for regular statements.

To run those checks against a real, isolated MySQL test server on Windows:

```powershell
# Configure DB_HOST, DB_PORT, DB_USER and DB_PASSWORD for the test server first.
$env:SQLSTUDIO_DBC_LIVE_TESTS = '1'
.\testing\test-suite\compile.ps1 -Action test -SkipBuild -TestArgs '--gtest_filter=DbcGeneralIntegrationTest.*:DbcMetadataIntegrationTest.*:DbcResultSetIntegrationTest.*'
Remove-Item Env:\SQLSTUDIO_DBC_LIVE_TESTS
```

The Windows runner and the top-level CMake test target use `DB_HOST`, `DB_PORT`,
`DB_USER`, and `DB_PASSWORD` (defaulting to `localhost`, `3306`, `root`, and an
empty password). The legacy `testing/test-suite` CMake target uses the equivalent
`TEST_DB_HOST`, `TEST_DB_PORT`, `TEST_DB_USER`, and `TEST_DB_PASSWORD` variables.
All three integration suites are skipped unless explicitly enabled; connection and SQL
errors fail the tests once enabled. The account needs permission to create and drop
schemas and tables for the general integration suite. Its tests create a uniquely
named `sqlstudio_dbc_<uuid>` schema and drop only that schema during teardown;
an interrupted process may leave it behind. The result-set integration suite
similarly creates and drops only its own `sqlstudio_dbc_result_<uuid>` schema,
never the shared `test` schema. The metadata integration suite is read-only.

Additional offline regressions can be selected with these suite filters:

- `CompactSidebar.*:HomeWelcomeLayout.*`: resource-backed layout checks, including
  Windows DPI/zoom and first-paint geometry. Run from the test-suite directory
  (the runner does this automatically); images resolve to the repository assets.
- `GRTCppModulesTest.*:GRTWrapperStandaloneTest.*`: module registration and wrapper
  contracts. Each module test registers its own prerequisites and runs independently.
- `SqlStringTest.*:SyncDiffTest.*:TableEditorInsertsBackendTest.*`: SQL formatting,
  catalog synchronization, and model INSERT storage. Sync comparisons normalize
  CRLF but compare the entire script; failures report sizes instead of SQL text.
- `WbModuleTestsForSqlStudioTest.*`: OS-name matching against the current
  application support list, not historical platform support.

## C/C++ Formatting

Use **clang-format 20.1.8**, matching the version pinned for CI:

```sh
python -m pip install -r tools/format-requirements.txt
python tools/check_format.py
```

On Windows (or anywhere `pwsh` is available), `run-clang-format.ps1` in the
repository root installs the pinned formatter into a cached virtual environment
on first use and then runs the same check:

```powershell
.\run-clang-format.ps1                          # changed and untracked files
.\run-clang-format.ps1 -Base origin/develop     # this branch, like CI
.\run-clang-format.ps1 -All                     # every non-ignored file
.\run-clang-format.ps1 -Base origin/develop -Fix  # reformat in place
.\run-clang-format.ps1 --fix-format             # same as -Fix
```

Both the script and `tools/check_format.py` also accept the GNU-style options
`--base REF`, `--all` and `--fix-format` (alias `--fix`).

The check covers whole C/C++ files changed since `HEAD` (staged and unstaged),
plus untracked files. To include committed changes on your branch, use:

```sh
python tools/check_format.py --base origin/develop
```

Pull requests run the same check against their target branch. Existing files
outside the change are not checked. Fix a reported file with
`clang-format -i path/to/file.cpp`, then rerun the check. Point your editor at the
same formatter version; pass `--clang-format /path/to/clang-format` to the check
if the executable is not on PATH.

`.clang-format-ignore` excludes vendored dependencies and generated/build
output. The `build/` directory also contains maintained sources, so it is not
excluded wholesale. For now, it also temporarily excludes every maintained source
folder (`backend/`, `frontend/`, `library/`, `modules/`, `plugins/`, `res/`,
`testing/`, `tools/`). To enforce formatting in a folder, remove its line. This check targets C/C++ files; Objective-C and Objective-C++
files are not included. Keep include ordering and per-file pointer alignment as
configured, and avoid unrelated repository-wide formatting changes.

## Build and Package Checks

Every pull request to `develop`, `master` or a `releases/*` branch, every
push to them and every `v*` tag runs the **Build** workflow (`.github/workflows/build.yml`). For each supported Linux
distribution (Ubuntu 22.04, 24.04, 26.04 and 26.10, Debian 12 and 13) it:

1. builds SqlStudio in a clean container of that distribution, because each one
   ships different library versions (libpython, GTK, ...),
2. packages the result as a `.deb` with `build/linux/make_deb.sh`,
3. installs the package in another clean container and checks that every
   binary and library resolves its shared libraries, that the bundled
   pyodbc module (used by the migration plugins) imports and that the bundled
   MySQL client connects to a MySQL server over TLS,
4. checks the package with that distribution's `lintian` (errors fail),
5. starts the application on a virtual display (`build/linux/smoke_test.sh`)
   and fails if it crashes, shows no main window, logs a Python traceback, or
   reports the distribution as unsupported.

On macOS (Apple Silicon, macOS 26 and later) the workflow builds
`SqlStudio.app` with Xcode, copies every library it loads into it
(`build/mac/bundle_app.py`) and packages it as a `.dmg`. A separate job
installs the `.dmg` on a fresh runner with Homebrew and the system-wide Python
hidden, checks that all library references stay inside the app, that the
signature is intact and that pyodbc imports, and runs the smoke test
(`build/mac/smoke_test.sh`).

On Windows (x64) the workflow builds the whole solution with the v143 toolset,
checks that every DLL resolves (`build/windows/check_dll_deps.ps1`) and runs
the native unit tests (`testing/test-suite`). The configuration depends on the
branch:

- **Debug** for pull requests to `develop` and pushes to it. The unit tests
  then run against the Debug libraries of the third-party bundle as well. No
  packages are made.
- **Release** for `master`, `releases/*` branches, `v*` tags and manual runs. The build
  is packaged twice: as a portable `.zip` that carries the Visual C++ runtime
  (`build/zip/make_zip.ps1`), and as an `.msi` built from that `.zip`
  (`build/msi`). A separate job unpacks the `.zip` on a fresh runner with the
  runner's Python taken off `PATH`, checks that every DLL resolves and that
  pyodbc imports, and runs the smoke test (`build/windows/smoke_test.ps1`). It
  then installs the `.msi` silently, runs the same checks on the installed
  copy, and checks that an uninstall removes it.

The **CI result** job sums up all the other jobs and fails if any of them
failed or was cancelled. It is the check to require in branch rules.

### Package versions

The numeric version (`x.y.z`) lives in `backend/wbprivate/studio/wb_version.h`
and changes only through `./set_version`. Before the build, CI runs
`tools/ci_version.sh --apply`, which adds a suffix that depends on the branch
or tag, and the run number (`github.run_number`) as the build number. It
writes both into `wb_version.h` in the workspace, so the About box,
`--version` and "Copy Version Info" show exactly which build is running.
Never commit these changes.

| Build | Version | `APP_RELEASE_TYPE` |
|---|---|---|
| `develop`, pull requests to it, other branches | `1.2.0-dev.<run>` | `dev` |
| `releases/x.y.z`, pull requests to it | `1.1.0-rc0.<run>` | `rc` |
| tag `vX.Y.Z-rcN` | `1.1.0-rcN` | `rcN` |
| `master`, pull requests to it, tag `vX.Y.Z` | `1.1.0` | (empty) |

The run fails when a `releases/x.y.z` branch or a `v*` tag does not match the
version in `wb_version.h`.

The suffix appears in the package names:

- **Linux:** `sql-studio-community_1.1.0~rc1-1~ubuntu24.04_amd64.deb`. The tilde
  makes dpkg sort pre-releases before the final release:
  `1.1.0~dev.N` < `1.1.0~rc0.N` < `1.1.0~rc1` < `1.1.0`. Release branch builds
  are `rc0.<run>` so that they sort before the first tagged RC.
- **macOS:** `SqlStudio-1.1.0-rc1-macos-arm64.dmg`. `CFBundleShortVersionString`
  stays `1.1.0`.
- **Windows:** `sql-studio-1.1.0-rc1-winx64.zip` and `.msi`. The MSI
  `ProductVersion` stays `1.1.0`. Every build of the same version therefore
  shares it, and `AllowSameVersionUpgrades` makes a newer `.msi` replace the
  installed one instead of installing next to it.

The packages and the smoke test results (screenshot and logs) are attached to
the workflow run as artifacts for 14 days. To try a package by hand, see
[testing/docker/linux-desktop](testing/docker/linux-desktop/README.md).

The third-party libraries (MySQL client, Connector/C++, GDAL, ANTLR runtime,
...) take a long time to build, so they are cached per distribution and
rebuilt only when `build/linux/list.txt`, `build/linux/build_3rdparty.sh` or
`build/linux/install_deps.sh` change (on Windows: `build/windows/libs.txt`,
`build/windows/build_3rdparty.ps1` or the toolset; the Debug libraries are
cached separately). A pull request can use caches saved by its own earlier
runs, on its target branch or on `master`, so the first run after such a
change takes longer.

A daily `Cleanup` workflow deletes the caches of closed pull requests and the
artifacts of older runs of each pull request, keeping only the newest one. It
can also be started by hand from the Actions tab; by default it then only
lists what it would delete.

## Releases

A release is always made from a `releases/x.y.z` branch, hotfixes included.
Changes travel `feature/*` → `develop` → `releases/x.y.z` → `master`, every
step through a pull request. The release owner is a code owner
(`.github/CODEOWNERS`).

### Versions

The version lives in `backend/wbprivate/studio/wb_version.h` and changes only
through `./set_version X.Y.Z`. The script also updates the Windows
`AssemblyInfo.cs` and the macOS `Info.plist`. Feature and fix pull requests
never change it.

- **`develop` always holds the next minor version.** Right after the cut of
  `releases/1.1.0`, the release owner opens a pull request on `develop` with
  `./set_version 1.2.0`.
- **A release branch inherits the version from `develop`**, so the cut changes
  nothing.
- **A major release** (`2.0.0`) is a separate `./set_version` pull request on
  `develop` before the cut.
- **Patch versions** only come from hotfix branches.
- **Never commit a suffix or build number.** CI adds `dev` / `rc` and the run
  number to each build (see "Package versions" under Build and Package Checks).

### Making a release

1. **Feature freeze.** The release owner creates `releases/x.y.z` from
   `develop` and pushes it. From then on, only fixes go into it, through pull
   requests to the release branch. Anything merged into `develop` after the cut
   goes into the next release.
2. **Bump `develop`** with a pull request: `./set_version <next minor>`.
3. **Release candidates.** Every push to the release branch, and every pull
   request into it, builds RC packages. For an RC meant for testers outside the
   team, the release owner tags `vX.Y.Z-rcN` (`rc1`, `rc2`, ...) on the release
   branch. The tag builds and publishes a pre-release (see Publishing).
4. **Release.**
   - Open a pull request `releases/x.y.z` → `master`. It holds the same code as
     the last RC. `master` only accepts pull requests from `releases/*`
     branches, merged with a merge commit.
   - After the merge, tag `vX.Y.Z` on `master`. The tag builds a draft
     release; check its files and publish it (see Publishing).
   - Merge back with a pull request `releases/x.y.z` → `develop`. It conflicts
     in `wb_version.h` (and the files `set_version` changes) every time: keep
     `develop`'s version, the next minor.
5. **Hotfix.** Create `releases/x.y.(z+1)` from the `vX.Y.Z` tag and commit
   `./set_version x.y.(z+1)` on it before the first push: CI fails on a release
   branch whose name does not match `wb_version.h`. After that, follow
   steps 3–4.

Release branches are never deleted, so they stay available as the base for
hotfixes. Only maintainers can create, move or delete `v*` tags.

### Publishing

The packages are published as GitHub releases of this repository, attached
to the tag that was pushed.

When every build and package test of a `v*` tag has passed (CI result), the
**Release** job collects the packages (`.deb` per distribution, `.dmg`, `.zip`,
`.msi`), writes `SHA256SUMS` and the release notes (the commits since the
previous tag) and runs `tools/publish_release.sh`:

| Tag | Release |
|---|---|
| `vX.Y.Z-rcN` | pre-release, published right away |
| `vX.Y.Z` | draft: check the files, then publish it |

The job requires the exact set of packages (a `.deb` for every distribution
of the Linux matrix, the `.dmg`, `.zip` and `.msi`), so a release never goes
out with a platform missing. GitHub renames release files with special
characters, so the `.deb` files are published without the Debian tildes,
e.g. `sql-studio-community_1.1.0-rc1_ubuntu24.04_amd64.deb`; the version inside
the package stays `1.1.0~rc1-1~ubuntu24.04`.

The files are uploaded to a draft first, so a release never appears with only
part of its files. If the job fails, re-run it: it fills in the existing draft
again. Publish a draft only after the Release job has finished. A release that
is already published is never changed; for a broken release, make a new tag.
The repository has immutable releases turned on, so the files and the tag of
a published release cannot be changed.

The job publishes with the workflow's `GITHUB_TOKEN`, with `contents: write`
for this job only. It runs in the `release` environment, which only `v*` tags
can use. Never move a `v*` tag: the job checks that the tag still points to
the commit the packages were built from, and fails otherwise. To fix an RC,
tag the next one.

The Download pages of the website list the packages of the latest release and
release candidate, read when the website is built. Every published release
starts a new build through a Cloudflare Pages deploy hook, kept in the
`SITE_DEPLOY_HOOK` repository secret (Settings → Secrets and variables →
Actions → Repository secrets; not a secret of the `release` environment, which
the Website workflow does not use). The Release job calls it for an RC, and the
**Website** workflow when a release is published by hand. Without the secret
both only warn. The Website workflow runs from the release's tag, so for a tag
made before the workflow existed, and to rebuild the website at any other
time, run the Website workflow by hand.

### Branch protection

| Branch | Pull request | Required check | Deletion and force-push |
|---|---|---|---|
| `develop` | approval by a code owner, threads resolved | `CI result` | blocked |
| `releases/**` | approval by a code owner, threads resolved, merge commit only | `CI result` | blocked |
| `master` | approval by a code owner, threads resolved, merge commit only | `CI result`, `PR source branch` | blocked |

`CI result` sums up the Build workflow and fails if any job failed, was
cancelled or did not start. Which jobs run on which branch is described under
Build and Package Checks. `PR source branch` fails a pull request to `master`
that does not come from a `releases/*` branch of this repository.

## Pull Request Guidelines

- Describe the problem and the change clearly.
- Link the related issue when applicable.
- Include screenshots for UI changes when helpful.
- Avoid unrelated refactoring in the same pull request.

## Discussions and Support

Project discussion happens in [GitHub Discussions](https://github.com/dante-d4f/sqlstudio/discussions).
If you are unsure whether something is a bug, feature request, or design topic,
start there.

## License

By submitting a contribution, you agree that your work will be distributed under
the same license as this project.
