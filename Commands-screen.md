# `screen`: direction of rebuild-cost change

`spm screen` compares two versions of a code base and, for every rebuild scope whose metrics moved,
gives two verdicts on the direction of its rebuild cost. It is static only. It never builds, runs or
profiles the app, and it reads the same per-scope metrics as [analyze](Commands-analyze).

> Status: added in 0.8.0. A verdict is a direction, never a build time. The forest was trained on
> measurements from one device, and neither verdict has been evaluated with developers or in CI.
> Treat a flag as a reason to measure, not as a measurement.

## Usage

```bash
# on the version to compare against
spm screen snapshot lib/

# after editing
spm screen compare lib/
spm screen compare lib/ --json
spm screen compare lib/ --fail-on either     # exit 1 when a scope is flagged slower
```

Both subcommands must run inside a git repository, because snapshots are keyed by commit.

### `snapshot`

```
spm screen snapshot <dirs> [--file <path>] [--package-config <path>]
```

Extracts the rows of `analyze` for the given directories and stores them under `.spm/screen/` at the
repository root. Run it on the version you want to compare against.

| Flag | Meaning |
|---|---|
| `--file`, `-f` | Keep only the scopes declared in this file. The directories are still analysed, so helpers and child widgets resolve. |
| `--package-config` | The resolved `.dart_tool/package_config.json` to analyse against, as for `analyze`. |

### `compare`

```
spm screen compare <dirs> [--against <commit>] [--file <path>]
                          [--package-config <path>] [--json]
                          [--fail-on rule|forest|either|both]
```

Extracts the working tree and compares it with one stored snapshot.

| Flag | Meaning |
|---|---|
| `--against`, `-a` | Commit (or prefix, or snapshot id) of the snapshot to compare against. |
| `--file`, `-f` | Compare only the scopes declared in this file, on both sides. |
| `--package-config` | As for `snapshot`. |
| `--json` | Print the report as JSON instead of text. |
| `--fail-on` | Exit with `1` when at least one scope is flagged slower by this verdict: `rule`, `forest`, `either` or `both`. |

### Choosing the baseline

Without `--against`, `compare` takes, in order:

1. the newest clean snapshot of an ancestor of HEAD. A snapshot of HEAD itself counts only when the
   working tree has uncommitted changes, because otherwise it would compare HEAD with HEAD;
2. failing that, the newest snapshot of any commit, reported as *not an ancestor of HEAD*.

With `--against`, a clean snapshot is preferred over a dirty one for the same commit. The reason the
baseline was chosen is printed with the report.

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Report printed, and no scope met `--fail-on` (or `--fail-on` was not given). |
| `1` | A scope met `--fail-on`, or there was no usable snapshot, no git repository, or an analysis error. |
| `64` | Usage error (missing or nonexistent directory, unknown flag). |

## The two verdicts

Scopes are matched across the two versions by file, scope type and scope name. A scope whose
fourteen metrics are all unchanged is counted as unchanged and not scored.

| Verdict | Reads | Says *slower* when |
|---|---|---|
| **count rule** | `treeNonConstWidgetCount` | the edit adds non-const widgets. A zero delta means *not slower*. |
| **forest** | eight metric deltas | the antisymmetric score `f(Δ) − f(−Δ)` is positive. Negative means *likely faster*, zero *no direction*. |

The forest is a frozen scikit-learn random forest (500 trees, `max_features="sqrt"`), trained on the
deltas of controlled structural variants and embedded in the package. It reads:

`treeNonConstWidgetCount`, `treeMaxWidgetNestingDepth`, `treeConstWidgetCount`,
`helperReferenceCount`, `treeCyclomaticComplexity`, `iterationWidgetCount`,
`valueObjectAllocCount`, `helperWidgetCount`.

Scoring the delta both ways makes the verdict flip exactly when an edit is reverted, so neither
version is privileged as the baseline. The Dart port is checked against the Python scores to `1e-12`
in `test/features/screening/forest_parity_test.dart`.

The two verdicts can disagree, and both are printed on purpose. In the study the package was built
for, the count rule agreed with the measured direction more often on real edit history, while the
forest did better on controlled variants.

A scope where only metrics outside the model moved gets **no verdict**: the extractor saw an edit,
but neither the rule nor the forest reads anything that changed.

## Warnings

A warning is attached to a scope, or to the whole report, when the delta may not come from the edit
itself:

| Warning | Why it matters |
|---|---|
| unresolved dependencies | Part of the tree could not be read (`closureResolved: 0`), so the delta may reflect resolution state. |
| package versions changed | `packageVersions` differs between the two rows: the delta may come from a dependency upgrade. |
| files skipped with compile errors | A file that does not compile emits no rows, so its scopes show as removed. |
| baseline from another spm version | An extractor change can move metrics with no code edit. |
| dirty baseline | The snapshot was taken with uncommitted changes, so it does not describe its commit exactly. |

## Limits

- A scope that is renamed or moved shows as one removed and one added scope, and neither is scored.
- An edit that moves none of the eight forest metrics gets no verdict.
- The verdicts describe the direction of a scope's rebuild cost. They do not predict frame time,
  jank or the size of a change.

## Files

See [Output Formats](Output-Formats#screen-snapshots-and-reports-screen) for the layout of
`.spm/screen/` and the `--json` report.

The embedded model is regenerated from an exported forest JSON with:

```bash
dart run tool/embed_forest.dart path/to/forest.json
```

which writes `lib/src/features/screening/data/model/forest_data.g.dart`, stamped with the JSON's
sha256.
