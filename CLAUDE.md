# NMDC-Schema Development Guide

## Authoritative conventions (see also)

The repository's committed contributor docs are the canonical source for schema-modeling and process conventions. This file does not duplicate them; consult them and keep them authoritative:

- `CONTRIBUTING.md`: Modeling Best Practice (naming, documentation, examples and counter-examples, enums for categorical values, PV `is_a`, reuse, placing classes under upper-level classes, ID patterning), the Current Policy vs Legacy Guidance table, and the ADR log pointer for recording decisions.
- `DEVELOPMENT.md`: prerequisites and local development environment.
- `MAINTAINERS.md` and the [infra-admin release runbook](https://github.com/microbiomedata/infra-admin/blob/main/releases/nmdc-schema.md) (in the separate `microbiomedata/infra-admin` repo): release procedure.
- `nmdc_schema/migrators/README.md`: migrator authoring and testing.

This guide adds the operational details and gotchas that are not (yet) captured in those files.

## Build/Lint/Test Commands
- Install: `uv sync` (installs the `dev` and `deps` groups by default)
- Build: `make all` or `make site`
- Clean: `make squeaky-clean`
- All tests: `make test`
- Python tests: `make test-python`
- Schema tests: `make test-schema`
- Run single test: `uv run pytest tests/test_file.py -v`
- Run doctest: `uv run python -m doctest -v path/to/file.py`
- Lint: `make linkml-lint` or `make linkml-lint-all` (outputs to local/linkml-lint-all.log)
- Check schema patterns: `uv run python src/scripts/schema_pattern_linting.py --schema-file src/schema/nmdc.yaml`
- View docs locally: `make serve` (in Docker: `uv run mkdocs serve --dev-addr 0.0.0.0:8000`)

Build prerequisites and gotchas:
- **`linkml-validate` is not sufficient for example data.** It checks the instance against the schema and nothing else. `tests/test_nmdc_schema_validation_plugin.py` additionally enforces QuantityValue unit alignment, comparing each `has_unit` against that slot's `storage_units` annotation, and it is what CI runs. A `QuantityValue` with a plausible but unlisted unit (`%` on `tot_org_carb`, whose `storage_units` allows only `mg/L`) passes `linkml-validate` and fails CI. Validate new or edited files in `src/data/` with `uv run pytest tests/test_nmdc_schema_validation_plugin.py`, not with `linkml-validate` alone.
- **`src/data/valid/` is the authoritative record of which shapes the schema supports.** Read it before describing what a class or a process chain means; the examples encode design decisions that are not visible from class definitions alone. `Database-isolate-from-culture-collection.yaml` exists specifically to show that an `OrganismSample` can come from a culture collection and reach `Culturing` and `Extraction` with no `Biosample` and no `Isolation`, which contradicts the natural reading of those classes as a fixed workflow.
- **Do not silence stderr on build and generate commands.** `linkml generate ... >/dev/null 2>&1` hides parser errors, and the generated artifact is committed, so a failed regeneration leaves a stale file in place that looks like fresh output. `linkml generate` does exit non-zero and print a clear `yaml.parser.ParserError` on unparseable input; the failure mode is losing that signal, then reading the previous artifact as a result. Check the exit code, or let the output through.
- `make all` needs `yq` (mikefarah/yq) on PATH (`brew install yq`); it is used to strip readonly metaslots and apply MIxS customizations. Java/ROBOT is NOT needed: the OWL artifact is produced by `linkml generate owl`.
- `squeaky-clean` runs `clean examples-clean shuttle-clean site-clean`; it deliberately leaves `src/schema/mixs.yaml` in place. Removing that file is a separate fast target (`mixs-yaml-clean`, just an `rm`); regenerating it (`make src/schema/mixs.yaml`) is the slow, network-dependent step. For a full-from-scratch rebuild including a fresh MIxS pull: `make squeaky-clean mixs-yaml-clean && make src/schema/mixs.yaml && make squeaky-clean all test`.
- CI tests Python 3.10, 3.13 and 3.14 (other workflows pin 3.12). `requires-python` is `>=3.10,<3.15`, so a too-new system Python (e.g. 3.15) is out of range and will break installs. Build and test against a supported interpreter.
- `local/.env` is optional. Its credential blocks (BioPortal key, NCBI BioSample Postgres, source MongoDB) are only consumed by specific scripts; `make all` and `make test` run without any of them.

## Script Entry Point Policy
- Keep `[project.scripts]` limited to package-backed, stable CLIs intended for default installs.
- Do not add ad-hoc aliases for `src/scripts/*` into `[project.scripts]`.
- For repo-local automation scripts, call them explicitly from Makefiles, e.g. `uv run python src/scripts/<name>.py`.
- Do not add new modules under `nmdc_schema/` (the published package) without a client-facing purpose; experimental and developer-only scripts go under `src/scripts/`.

## Dependency Management

This is a uv repo, like its sibling `submission-schema`. It moved from Poetry in https://github.com/microbiomedata/nmdc-schema/issues/2761.

- `uv.lock` is the tracked lock file. Never commit a `poetry.lock`; `.gitignore` covers it and the `lockfile-guard` job in `lint.yaml` fails if one is tracked.
- After editing `pyproject.toml`, run `uv lock` and commit `uv.lock`. Plain `uv lock` keeps the versions already locked; use `uv lock --upgrade-package <name>` to move one package deliberately. CI runs `uv lock --check` in `main.yaml` to catch drift.
- `uv sync` installs the `dev` and `deps` groups (`[tool.uv] default-groups`). Use `uv add` / `uv add --group dev` rather than editing the lists by hand when adding a package, then check the result against the conventions below.
- Before tightening any pin in `pyproject.toml` (especially `linkml`), check that `submission-schema` still resolves. nmdc-schema is a library, so a tighter pin propagates to consumers even when nmdc-schema itself does not exercise the feature. `linkml` and `linkml-runtime` versions must be paired (a runtime release can drop something the matching `linkml` references).
- `pyproject.toml` conventions: upper-bound policy (packages at 1.0 or above cap at the next major, pre-1.0 cap at the next minor); PEP 508 form (`"pkg>=min,<max"`, not the Poetry caret); alphabetical ordering within each dependency group; runtime deps in `[project.dependencies]`, dev tools in `[dependency-groups] dev`, `deptry` in its own `deps` group; transitive packages pinned for security are also added to `[tool.deptry] per_rule_ignores.DEP002`; comments cite the issue number that motivated a pin.

## Released migrators

Partial migrators residing under `nmdc_schema/migrators/partials/migrator_from_X_to_Y/` are migrators that only _partially_ migrate a database from conforming to one schema version to another. Partial migrators are invoked by a top-level migrator. Do not make functional changes to top-level migrators or partial migrators. You may make non-functional changes to them, such as modifying comments. Migrators serve as the authoritative record of how data in the NMDC Mongo database has been transformed over time. In summary: New breaking schema changes get new migrators, not changes to old ones.

Whether a release needs a migrator at all is a conformance question, not a version-number question: if every database valid under the old schema is still valid under the new one, no migration is needed. Record that with a no-op migrator (with the reason noted in the PR and the migrator's docstring) rather than shipping nothing. The authoritative explanation and the `make migrator` workflow are in [`nmdc_schema/migrators/README.md`](nmdc_schema/migrators/README.md) (which this section does not duplicate); backfilling no-op migrators for past releases that lack them is tracked in [Implement "no op" migrators for recent releases](https://github.com/microbiomedata/nmdc-schema/issues/3180).

## Workflow security and linting (actionlint + zizmor)

The GitHub Actions workflows in `.github/workflows/` are security-sensitive: they carry permissions, secrets, and the PyPI release path. Two static tools audit them:

- `actionlint`: workflow syntax, deprecated action references, and shell bugs in `run:` steps. It only lints shell in `run:` blocks when `shellcheck` is on PATH, and inline Python when `pyflakes` is on PATH; without those it silently skips its strictest checks. For a full-strength run install both (`brew install actionlint shellcheck`, `pipx install pyflakes`).
- `zizmor`: workflow security audit (credential persistence, cache poisoning, template injection, and more). Its default (`regular`) persona is what CI reports to code scanning; `--persona pedantic` surfaces extra lower-signal audits (excessive-permissions, undocumented-permissions, concurrency-limits, anonymous-definition) that the default hides.

When developing in this repo, if these tools are available in the active environment, run them against the workflows as a routine self-check. Do this whenever a workflow is edited, and opportunistically on any substantive session even when no workflow changed:

```bash
actionlint                                       # with shellcheck + pyflakes on PATH
uvx zizmor .github/                    # default persona (what CI reports)
uvx zizmor --persona pedantic .github/ # stricter, optional
```

Do not install the tools just to run this, and do not treat their absence as a failure; skip the check when they are not present. `actionlint` is a Go binary (`brew install actionlint`). `zizmor` runs with no install via `uvx zizmor` or `pipx run zizmor`.

As of June 2026 the workflows pass both `actionlint` (with shellcheck + pyflakes) and `zizmor` at default and `--persona pedantic`, with two deliberate exceptions. Act on new findings, but do not re-report these known, triaged ones:

- The credential-persistence (`artipacked`) findings on `deploy-docs.yaml` and `test-pages-build.yaml` are intentional, because those workflows push to gh-pages with the persisted token. They are suppressed inline with `# zizmor: ignore[artipacked]` and a reason. Proper token-scoped hardening stays open in #3147.
- The `pypi-publish.yaml` cache-poisoning and credential-persistence findings were fixed in #3160 (removed the release-trigger dependency cache; set `persist-credentials: false`). The `persist-credentials: false` change is validated by analysis, not a live run; confirm it with a pre-release before relying on it. Closed #3148.
- The pedantic-persona findings (excessive-permissions, concurrency-limits, undocumented-permissions, anonymous-definition) were fixed in #3162 by scoping permissions to the job with a top-level `permissions: {}` deny-all, adding concurrency groups (the publish job uses `cancel-in-progress: false`), documenting each elevated scope, and naming jobs. Closed #3161.

When editing permissions, keep the established pattern: top-level `permissions: {}`, and grant the minimum at the job level with an inline comment saying why. Do not edit `pypi-publish.yaml` casually; it is the release path and only fully exercises at publish time.

CI also runs zizmor in a non-blocking job that reports to code scanning (the Security tab), added in #3149. It audits all of `.github/`, so `dependabot.yml` is checked too, and it also runs weekly because the known-vulnerable-actions audit depends on advisories that change without a commit here. The local check is for faster, in-development feedback.

## Python linting and tooling

`ruff` is the single linter and formatter. It replaced black/autopep8 (formatting), flake8 (E/F/W), isort (I), bandit (the `S` security rules), and pydocstyle (D); those packages were removed from the dev group. `mypy` (types), `pylint`, `vulture`, and `pyroma` are kept because ruff does not fully cover them. `deptry` checks for unused/missing dependencies.

- Config lives in `[tool.ruff]` in `pyproject.toml`. Generated artifacts (`nmdc.py`, `nmdc_pydantic.py`, `nmdc_materialized_patterns.yaml`), `notebooks/`, and the frozen `migrators/partials/` are excluded.
- `make lint` runs `ruff check .` (the blocking CI gate, currently the `F`/pyflakes rules). `make format` runs `ruff format` + `ruff check --fix`.
- CI: `.github/workflows/lint.yaml` runs `ruff check` (blocking) plus a non-blocking `ruff check --select S` security scan. Formatting is not yet gated (the code is not uniformly format-clean); the one-time sweep is tracked in #3166. The security backlog (timeouts, hardcoded /tmp in `src/scripts`) is #3164; once cleared, add `"S"` to `select` and drop the separate step. mypy typing cleanup is #3165.
- ruff `S` reproduces bandit's findings, so bandit is redundant here. The in-repo `ruff` + `zizmor` (workflows) pair covers what CodeQL was doing for this repo (CodeQL had 0 open Python alerts), if a move away from CodeQL is wanted.

**YAML safety:** always use `yaml.safe_load` and `yaml.safe_dump` in authored code, never `yaml.load`/`yaml.dump` (even with `FullLoader`). The repo is uniformly on the safe variants as of #3163; keep it that way. linkml's own `yaml_dumper` is separate and fine.

Dependabot security updates and alerts are on; `.github/dependabot.yml` adds grouped weekly version updates for the `github-actions` and `pip` ecosystems. Secret scanning is on.

## Code Style Guidelines
- Follow PEP8 conventions; format with `ruff format` (black-compatible)
- Use snake_case for variables/functions, PascalCase for classes
- Type annotations required for all parameters and returns
- Imports: stdlib first, third-party next, local modules last
- Docstrings use triple double quotes with examples
- Prefer specific exception handling with descriptive messages
- Use pathlib for file operations instead of os.path
- Write verbose, descriptive variable and function names
- Use None return values to indicate absence of a result

## Mappings and structured aliases

The rules for `exact_mappings`, `close_mappings`, `related_mappings`, `broad_mappings`, `narrow_mappings`, generic
`mappings`, `meaning`, `class_uri`, `slot_uri` and `see_also` are in one place, the "Mapping schema elements to
external terms" section of `src/docs/maintaining-the-schema.md`. Read it before adding or changing a mapping, and
change that section rather than restating the rules here.

**`structured_aliases`** requires `literal_form`, a SKOS predicate
(`EXACT_SYNONYM`, `NARROW_SYNONYM`, `BROAD_SYNONYM`, `RELATED_SYNONYM`),
and `source` (a real, publicly resolvable URL identifying where the alias
comes from). Use `source`, not `contexts`: `source` means "where the alias
comes from" (StructuredAlias metamodel), which is what we record; `contexts`
means "the context in which the alias applies," which is different. When the
authoritative source is access-restricted (e.g. the JGI Isolate form
template), put the best public URL in `source` and a one-line caveat in
`notes`. Per-alias rationale (e.g. why a predicate is NARROW rather than
EXACT) also goes in `notes`, not in a YAML `#` comment. Plain `aliases` is
for unattributed synonym strings.

## Documenting modeling decisions, not debates

Element `description`, `comments`, and `notes` state the current modeling
decision as fact. Do not narrate a debate in them ("DEBATED", "X thinks...",
alternatives under discussion), and do not name colleagues. Track an open
question in a GitHub issue and link it with `see_also`.

## MIxS import pipeline (`makefiles/mixs.Makefile`)

`src/schema/mixs.yaml` is generated, never hand-edited. The pipeline pulls a
MIxS subset with `do_shuttle`, applies yq customizations, injects
NMDC-specific enums, then strips readonly metaslots. Operational details that
are easy to miss:

- The imported MIxS slot set is defined by
  `assets/import_mixs_slots_regardless.tsv`; change what is imported there.
- `assets/yq-for-mixs-customizations.txt` is applied by running only the lines
  that start with a single quote (`grep "^'"`). A line commented with `#` is
  disabled, not merely annotated.
- The `assets/other_mixs_yaml_files/*.yaml` enums (e.g. `CurLandUseEnum`) are
  injected *after* the yq-customization step, so a `yq`
  command that targets an injected enum earlier in the pipeline will no-op.
- The pipeline drops `in_subset` and `subsets` on the way out; do not rely on
  them surviving into `mixs.yaml`.

## LinkML Readonly Metaslots — Do Not Assert
The LinkML metamodel defines 12 slots that are **readonly** — populated
automatically by the schema loader or generators. Never add these to
hand-edited schema YAML files under `src/schema/`. If they appear in
generated files (like `mixs.yaml`), the build pipeline in
`makefiles/mixs.Makefile` strips them via `yq eval`.

The 12 readonly slots split across two metamodel element types. Tooling that
filters on them needs the distinction; a list of all 12 read as slot-level has
already produced a false bug report.

On `SlotDefinition` (7), so reachable on a slot or in `slot_usage`:
`definition_uri`, `domain_of`, `from_schema`, `imported_from`, `is_usage_slot`,
`owner`, `usage_slot_name`.

On `SchemaDefinition` (5), never present on a slot even after induction:
`generation_date`, `metamodel_version`, `source_file`, `source_file_date`,
`source_file_size`.

Context: PR #2696 (dematerialize mixs.yaml), issue #2663.

## Permissible-value hierarchies (`is_a`)

Permissible values may declare `is_a: <other-pv-name>` (the name/key of another
PV in the same enum) to record that one value is a more specific kind of
another (e.g. `sequel_IIe is_a sequel_II`, `hiseq_2500 is_a hiseq`). Most enums
are flat; `is_a` is an optional, deliberate addition for the cases where a real
specialization holds, and is read downstream for grouping, rollup, and
querying. Assert it only where the relationship genuinely holds. Decision
guidance: `CONTRIBUTING.md` (Modeling Best Practice).

It does not currently change JSON-Schema validation or require migration (enums
still compile to a flat value list), so it is non-breaking to merge.

**OWL is deprioritized; do not enable `--enum-inherits-as-subclass-of`.**
LinkML 1.10.0's `linkml generate owl --enum-inherits-as-subclass-of` would
emit PV `is_a` as OWL `subClassOf` (the only way the hierarchy reaches a
machine-actionable artifact). The OWL build does **not** set this flag
(checked `Makefile`, `project.Makefile`, `gen-project-config.yaml`), and we
are intentionally leaving it off for now. Revisit only as part of a
deliberate OWL re-prioritization.

Context: issue #3120.

## Architectural Changes (Oct 2025 – Feb 2026)
Reviewers and contributors should be aware of these changes (Oct 2025
through Feb 2026) that affect the build system and project layout:

- **Makefile reorganization** (PR #2848, 2026-02-26): `project.Makefile`
  was split. MIxS pipeline moved to `makefiles/mixs.Makefile`, migrator
  targets to `makefiles/migrators.Makefile`. RDF conversion tooling and
  related Python scripts were removed. The main `Makefile` includes all
  three via `include` directives.
- **Unified LinkML CLI** (PR #2839, 2026-02-20): Build commands switched
  from legacy `gen-owl`, `gen-json-schema`, etc. to `linkml generate owl`,
  `linkml generate json-schema`, etc. Old `gen-*` entry points still exist
  in linkml but are no longer used here.
- **LinkML 1.10.0 upgrade** (PR #2849, 2026-02-26): Adds new OWL flags
  like `--enum-inherits-as-subclass-of`. Drops Python 3.9.
- **Dead code removal** (PR #2846, 2026-02-26): Removed `about.yaml` and
  experimental scripts that were no longer referenced.
- **Downloads page** (PR #2302, 2026-02-21): Schema-derived JSON and YAML
  files are now downloadable via the docs website.

## Example Data Guidelines

### Examples on enum-ranged slots

A slot whose range is a closed enum may carry a short `examples:` block, and in
practice most do (most MIxS-derived enum slots keep a single valid permissible
value as the example). Do not duplicate the entire permissible-value list as
examples, but a single valid value is fine and expected. Some slots still carry
a stale free-text example inherited from MIxS that lists non-permissible values
(a comma-separated string); fix those to a valid permissible value rather than
deleting the block.

### Invalid examples: single point of failure
Each file in `src/data/invalid/` must be invalid for **exactly one
reason**. When modifying the schema (moving, removing, or renaming
slots), check whether any invalid example files use those slots
incidentally. If so, remove or update those fields so each file
continues to fail for only its originally intended reason.

To find affected files:
```bash
grep -rl 'slot_name' src/data/invalid/
```

### Valid examples: handling derived files in PRs
Do not manually edit generated/derived files like `nmdc_schema/nmdc.py`
or `nmdc_schema/nmdc_materialized_patterns.yaml`. These are regenerated
by `make all` and are part of the packaged artifacts.

- **Do not commit generated `nmdc_schema/` files during feature
  development.** `make release` regenerates and commits these
  artifacts; development PRs don't. If they show up in your diff,
  restore them from `main`:
  `git checkout origin/main -- nmdc_schema/nmdc.py nmdc_schema/nmdc_materialized_patterns.yaml nmdc_schema/nmdc_pydantic.py nmdc_schema/nmdc.schema.json nmdc_schema/nmdc_materialized_patterns.json nmdc_schema/nmdc_materialized_patterns.schema.json`
- You should still run `make all` locally to verify your schema changes
  build correctly, but do not stage or commit the resulting generated
  files.

### QuantityValue slot names — `has_numeric_value`, not `has_value`
The `QuantityValue` class in this schema has these slots:
`has_numeric_value`, `has_unit`, `has_minimum_numeric_value`,
`has_maximum_numeric_value`, `has_raw_value`. There is **no `has_value`**
on QuantityValue. Example data (and test fixtures) must use
`has_numeric_value`:

```yaml
# Right
gc_content:
  type: nmdc:QuantityValue
  has_numeric_value: 54.0
  has_unit: "%"

# Wrong — `has_value` is not a slot on QuantityValue
gc_content:
  type: nmdc:QuantityValue
  has_value: 54.0
  has_unit: "%"
```

The `linkml examples` runner (validating against the materialized
artifact in closed mode) rejects the wrong form with
`Additional properties are not allowed ('has_value' was unexpected)`.
The pytest validation plugin can be more permissive, so this can pass
unit tests and still fail the build at the examples step.

### Don't put scalar constraints on wrapper-class-ranged slots
`minimum_value`, `maximum_value`, and `pattern` are scalar constraints.
On a slot whose range is a wrapper class (`QuantityValue`, `TextValue`,
`ControlledIdentifiedTermValue`, etc.), they generate JSON Schema
keywords (`minimum`/`maximum`/`pattern`) that sit alongside the `$ref`
to the wrapper class. JSON Schema's numeric/string keywords only apply
to numeric/string instances — when the value is an object, those
keywords are silently ignored. The build passes, but no enforcement
happens.

Verified 2026-05-01: `gc_content` with `range: QuantityValue` +
`minimum_value: 0` + `maximum_value: 100` accepts a value of
`has_numeric_value: 123` without complaint. The same constraints on
`completeness` (`range: float`) correctly reject a value of -50.
See https://github.com/microbiomedata/nmdc-schema/issues/3007 for the
parallel `structured_pattern` case (silent ignore on wrapper slots).

If you need real bounds on a wrapper-class-ranged slot, write a
LinkML rule against the inner scalar slot (e.g. `has_numeric_value`),
not a slot-level `minimum_value` on the outer slot.

### YAML implicit type pitfalls in example data
YAML parses bare `yes`, `no`, `true`, `false` as booleans and bare
dates like `2023-06-15` as `datetime.date` objects. When these values
are meant as strings (e.g. `YesNoEnum` permissible values,
`has_raw_value` on `TimestampValue`), they must be quoted:

```yaml
# Wrong — parses as boolean True
single_colony_isolation: yes

# Right — stays as string "yes"
single_colony_isolation: "yes"

# Wrong — parses as datetime.date(2023, 6, 15)
has_raw_value: 2023-06-15

# Right — stays as string "2023-06-15"
has_raw_value: "2023-06-15"
```

## Release Process

Releases are made with one command, `make release`, run on an up-to-date `main` by a member of the
`schema-admins` team. The step-by-step checklist is
[`infra-admin/releases/nmdc-schema.md`](https://github.com/microbiomedata/infra-admin/blob/main/releases/nmdc-schema.md).
The publish workflow is `.github/workflows/pypi-publish.yaml`.

### Version and tag format

- The version lives in `pyproject.toml` (`version = "..."`, PEP 440). It changes only in release commits.
- Releases are `X.Y.Z` or `X.Y.ZrcN` in `pyproject.toml`. The tag is `vX.Y.Z` or `vX.Y.Z-rc.N`, and
  `package.json` holds `X.Y.Z` or `X.Y.Z-rc.N`. `src/scripts/release.py` derives both from `pyproject.toml`.
- Historical tags used other formats (`v11.25`, `rc1`, `-rc2`). Don't create tags by hand.
- `src/schema/nmdc.yaml` stays `version: 0.0.0` in git. `make set-version` writes the `pyproject.toml`
  version into it before a build. Never commit that change.
- Between releases, `pyproject.toml`, `uv.lock`, `package.json` and the committed generated files on
  `main` all carry the last release's version.

### Making a release

```bash
make release BUMP='minor rc'   # 11.25.0 -> 11.26.0rc1, tag v11.26.0-rc.1
make release BUMP=rc           # 11.26.0rc1 -> 11.26.0rc2
make release BUMP=stable       # 11.26.0rc2 -> 11.26.0
make release BUMP=patch        # 11.26.0 -> 11.26.1
```

`BUMP` takes one or more `uv version --bump` components: `major`, `minor`, `patch`, `rc`, `stable`.
From a release candidate, `BUMP=minor` skips to the next minor (`11.26.0rc1` -> `11.27.0`); use
`stable` to release the candidate.

`make release` checks that you're on a clean `main` level with `origin/main`, that the tag is new, that
`gh` is logged in, and that a migrator exists for the new version (see "Released migrators"). It shows the
old and new versions and asks before changing anything. It then writes the version, runs
`make squeaky-clean all test`, commits the regenerated artifacts with `pyproject.toml`, `uv.lock` and
`package.json` as `Release vX.Y.Z`, tags, pushes the commit and tag with `git push --atomic`, and creates
the GitHub release with generated notes. Creating the release triggers `pypi-publish.yaml`. Release
commits go straight to `main`; there is no release-prep PR. If a step fails before the commit, the
working tree is left as it is.

Use a current uv. `uv version --bump` rewrites `uv.lock`, and an older uv than the one that last wrote
the lock rewrites it in an older format; `make release` stops if `uv.lock` changes beyond the version line.

`make release BUMP=... RELEASE_OPTS=--no-push` stops after the local commit and tag, for rehearsals.
`RELEASE_OPTS=--yes` skips the confirmation prompt.

### What the publish workflow checks

`pypi-publish.yaml` runs `src/scripts/release.py check-artifacts --tag "$GITHUB_REF_NAME"`, then rebuilds
the artifacts and fails if they differ from the committed ones (`git diff --exit-code -- nmdc_schema/`).
The wheel ships the committed files. Changes to this workflow only fully run at publish time, so test
them with a release candidate.

### PyPI behavior

The `pyproject.toml` version is the PyPI version: tag `v11.17.0-rc.1` is PyPI `11.17.0rc1`.

Pre-release versions are **not installed by default**. Users must opt in:
```bash
pip install nmdc-schema==11.17.0rc1   # specific version
pip install --pre nmdc-schema          # latest including pre-releases
```

### npm consumers

`package.json` lets npm install the JSON artifacts from a release tag, e.g.
`"nmdc-schema": "github:microbiomedata/nmdc-schema#v11.26.0"`, then
`import schema from "nmdc-schema/nmdc_materialized_patterns.json"`. It is `private` and has no
`scripts` on purpose (npm runs `prepare` on git dependencies). Never commit a `package-lock.json`.

### When to pre-release

- Schema changes that affect downstream consumers (nmdc-runtime,
  nmdc-server) and need integration testing before committing to a
  full release.
- Large structural changes (new classes, slot migrations) where you
  want reviewers to `pip install` and test before merging follow-up PRs.
- Changes to `pypi-publish.yaml` or `src/scripts/release.py`.

## Docker Development
- Start env: `docker compose up --detach`
- Connect: `docker compose exec app bash`
- Working dir: `/nmdc-schema`

## Troubleshooting

### Entry Points
If `uv run <command>` fails with "Command not found", rebuild the environment: `rm -rf .venv && uv sync`.

Essential commands that should work:
- `uv run do_shuttle --help` (from sheets-and-friends)
- `uv run gen-linkml --help` (from linkml)
- `uv run gen-pydantic --help` (from linkml)
