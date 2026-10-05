# Scope Performance Metrics (SPM)

SPM is a Dart CLI and Flutter package for measuring rebuild scopes. It finds `State` classes,
consumer widgets, and state-management builder callbacks, then records static build-tree features
for each scope as JSONL. It can also instrument `State` classes and collect runtime measurements
from a profile-mode Flutter process.

The package installs an `spm` executable. Flutter code that SPM instruments uses the public
`package:spm/spm.dart` API.

Package page: [pub.dev/packages/spm](https://pub.dev/packages/spm)

Archived on Zenodo: [10.5281/zenodo.23171328](https://doi.org/10.5281/zenodo.23171328) (latest
version; 0.8.0 is [10.5281/zenodo.23171329](https://doi.org/10.5281/zenodo.23171329)).

## Commands in the workflow

Static analysis produces the manifest consumed by injection and profiling:

```mermaid
flowchart LR
    analyze([analyze]) --> results[results.jsonl]
    results --> inject([inject])
    inject --> source[instrumented source]
    source --> run([run])
    run --> profiler[profiler.jsonl]
    results -. "run injects and launches in one step" .-> run

    isolate([isolate]) --> widgets[standalone widgets]
    widgets --> map[diagnostics in map.jsonl]
    validate([validate]) --> gate[structural mutation gate]
    snapshot([screen snapshot]) --> store[.spm/screen/]
    store --> compare([screen compare])
    compare --> verdicts[direction verdicts]
```

| Command | What it does |
|---|---|
| [analyze](Commands-analyze) | Finds rebuild scopes and emits static build-tree metrics as JSONL. |
| [inject](Commands-inject) | Changes matching `State` classes to use `SpmState`, or removes those changes. |
| [run](Commands-run) | Injects, launches Flutter in profile mode, and collects profiler events. |
| [isolate](Commands-isolate) | Extracts rebuild scopes into smaller Dart files for targeted profiling. |
| [validate](Commands-validate) | Rejects widget mutations that change more than widget-tree structure. |
| [screen](Commands-screen) | Compares two versions and gives a direction verdict for each changed rebuild scope. *(Added in 0.8.0.)* |

## Choose a page

- Follow [Getting Started](Getting-Started) for installation and a first run.
- Use the command pages when you need flags, defaults, or operational details.
- Read [Extracted Features](Extracted-Features) for the metrics emitted by `analyze`.
- Read [Output Formats](Output-Formats) before consuming either JSONL stream.
- See [Architecture](Architecture) for module boundaries and data flow.
- See [Development](Development) and [Contributing](Contributing) before changing the code.

## Package facts

| | |
|---|---|
| Language | Dart 3.9.2 or newer; Flutter 3.3 or newer |
| Architecture | Feature modules with `data/`, `domain/`, and `presentation/` layers |
| Error handling | `Either<Failure, T>` in data and domain layers |
| Output | JSON Lines, one record per line |
| Public API | `package:spm/spm.dart` |
| CLI entry point | `bin/spm.dart` → `lib/src/runner.dart` |
