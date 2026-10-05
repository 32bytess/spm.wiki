# Architecture

SPM exposes one public library, `package:spm/spm.dart`, for Flutter code that uses `SpmState`. The
CLI remains internal under `lib/src/`. Its five feature modules separate data access, domain logic,
and command wiring with a `data/` → `domain/` → `presentation/` layout.

## Top-level layout

```
lib/
├── spm.dart             # public Flutter integration API; exports SpmState
└── src/
    ├── core/
    │   ├── analysis/    # package_config.dart, type_predicates.dart (shared by both commands)
    │   ├── constants/
    │   ├── errors/      # failures.dart: 17 Failure subclasses, CompoundFailure among them
    │   ├── injection/   # static service locators (AnalysisDI, IsolationDI, InjectionDI, ValidationDI…)
    │   ├── loggor/      # SpmLogger (use instead of print)
    │   └── types.dart   # shared type aliases (Result<T>, AsyncResult<T>, JsonRecord, …)
    │
    └── features/
        ├── analysis/    # static AST analysis  → analyze
        ├── injection/   # code transformation + app execution → inject / run
        ├── isolation/   # rebuild-scope extraction → isolate
        ├── profiler/    # runtime-side API imported by the instrumented app
        ├── screening/   # snapshots + direction verdicts → screen
        └── validation/  # structural-mutation gate → validate
```

Each feature follows the same three-layer layout:

```
<feature>/
├── data/
│   ├── data_sources/
│   ├── models/
│   └── repositories/
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── use_cases/
└── presentation/        # one Command subclass, wiring CLI args → use cases via the feature's DI
```

## Features

| Feature | Command | Responsibility |
|---|---|---|
| **analysis** | [analyze](Commands-analyze) | Walks Dart files, finds every rebuild scope (the same kinds `isolation` detects), extracts build-tree metrics from each scope's body, skipping the callbacks a rebuild cannot run (`core/rebuild_path.dart`, shared with `isolation` so both commands prune the same slots), via feature *sets* → specialized *extractors* and *visitors*. `TreeExtractor` returns an `ExtractionSet`, pairing the feature set with the closure of files it read, so each row can report its dependencies and any it could not resolve. A library outside the analyzed directories is read too: `AnalysisContextCollection.contextFor` throws for a pub-cache path, so `TreeExtractor` builds one collection per package root against the project's own `package_config.json`, which `--package-config` pins across repeated runs over the same project. That parameter lives on `AnalysisContextCollectionImpl` rather than on the public factory, and `analyzer_package_config_smoke_test.dart` fails if it moves. A library that resolves while carrying an error is refused rather than read, since its types come back null and its widgets would classify as value objects. Streams `AnalysisResultEntity` records as JSONL. `--scope-types` narrows the emitted kinds. |
| **isolation** | [isolate](Commands-isolate) | Finds rebuild scopes (`State`, `ConsumerWidget`/`HookConsumerWidget`, builder patterns like `BlocBuilder`/`Consumer`/`Selector`/`Obx`/`GetX`/`Observer`) and transplants each into a self-contained `.dart` file, grouped by type, lifting the bindings the scope closed over onto the generated `State` and formatting the output directory. Dependencies that build UI are inlined whole, repo-local and third-party alike, and a widget arrives with the base class it extends and its companion `State`, since a broken supertype chain would change what `analyze` counts. Third-party UI is inlined because a stand-in widget has an empty `build`, so a file full of them describes a tree the app never built, and since 0.7.0 `analyze` reads a package library in place, so the two rows describe the same tree rather than diverging. `helpers/ui_surface.dart` holds the predicate both the AST gate and the element-model gate ask, `helpers/inline_budget.dart` counts how much third-party source one scope carried and records which hosted packages it came from, and `helpers/flutter_namespace.dart` names the declarations that would shadow a Flutter export, which `visitors/namespace_renamer.dart` then carries under a mangled name instead of standing in for. Everything else, meaning models, services, constants and the third-party symbols that build no UI, gets a declaration-only stand-in from `data/data_sources/emitters/shim_emitter.dart`, which mirrors the original's supertype so widget-versus-value-object classification survives, passes a `child`, `children` or `body` argument through to its build, and hands back real values through `helpers/default_values.dart` and `emitters/stub_emitter.dart` rather than throwing. `--no-inline-third-party` restores the older behaviour outright, where every third-party symbol was stood in for. Before any of that runs, `--prune-non-rebuild` drops what a rebuild cannot reach: `visitors/non_rebuild_body_eraser.dart` empties the body of a handler closure while keeping its signature and its place in the tree, and the transplant drops the members of the scope's class `build()` cannot reach, so the dependency crawl never enters them. References the analyzer resolved to nothing, an extension behind a refused import or anything at all in a project whose `pub get` failed, are rebuilt from their call sites by `emitters/synthetic_shim_emitter.dart`. Imports are gathered by `emitters/import_collector.dart`, keyed by URI and prefix so an `as` clause survives, and gated to `dart:` and `package:flutter/` by `helpers/sdk_uris.dart`, whose companion `helpers/project_paths.dart` answers the other half of the same question for the three callers that ask whether a path is the project's own. `verifier/output_verifier.dart` then analyses the written files in process and reports per-file diagnostics into the mapping JSONL; it reads and never writes. Those diagnostics also decide whether the inlining paid: a scope that carried third-party source and still does not analyse is extracted again with it stood in for, and the version with fewer errors is kept, so inlining can never leave a row worse than shimming would. DI class: `IsolationDI`. The scope-kind lists and predicates live in `AppConstants.rebuildScopeTypes` and `analysis/.../extensions/state_class_detector.dart`, shared with the analysis feature. |
| **injection** | [inject](Commands-inject), [run](Commands-run) | Reads the analysis JSONL, skips rows whose `scopeType` is not `State`, and rewrites each target `State` class to `extends SpmState<T>` (adding an `instanceId` getter and the `SpmState` import); modes `inject` / `remove`. `run` then launches the app and connects to its Dart VM Service over WebSocket to collect `ext.spm.profiler` events. |
| **profiler** | (imported by the app) | Runtime-side API. `SpmState.setState` picks `SpmProfiler.monitor()` under `--profile` or `SpmProfiler.monitorDataFlow()` under `--debug`, measuring frame timings and rebuild counts and emitting events back to SPM over the VM Service. |
| **screening** | [screen](Commands-screen) | Stores `analyze` rows per commit in `.spm/screen/` (`data/snapshot_store.dart`, `data/git_info.dart`) and compares the working tree with one. `domain/use_cases/compare_use_case.dart` is pure, with no file system and no git: it matches scopes by file, type and name and scores each one whose metrics moved with `domain/count_rule.dart` and `domain/forest_model.dart`. The forest is inference only. It walks the exported thresholds of the frozen scikit-learn model, which `data/forest_loader.dart` decodes once per process from the gzipped constant that `tool/embed_forest.dart` generates into `data/model/forest_data.g.dart`, so the command needs no asset lookup at run time. `analyze` output is reused unchanged: screening adds no metric of its own. *(Added in 0.8.0.)* |
| **validation** | [validate](Commands-validate) | Static gate deciding whether a mutation is a clean structural variant of a base file. DI class: `ValidationDI`. See [AST Internals](Validate-Internals). |

## Core layer (`lib/src/core/`)

- **`types.dart`** holds all shared type aliases. The key ones are `Result<T> = Either<Failure, T>`,
  `AsyncResult<T>`, `StreamResult<T>`, `AsyncVoidResult = AsyncResult<void>`,
  `AsyncVoid = Future<void>` (data layer, may throw), and `JsonRecord = Map<String, dynamic>`. Always
  use these aliases; never spell out the full types inline.
- **`errors/failures.dart`** defines 17 typed `Failure` subclasses (e.g. `InjectionFailure`,
  `RunAppFailure`, `FlutterAnalyzeFailure`), `CompoundFailure` among them, which aggregates several
  failures into one. 0.7.1 removed two that were only ever constructed inside a catch arm for an
  exception nothing threw.
- **`injection/`** holds static service locators built on lazy singleton getters (`??=`), with no
  external DI framework. Each DI class exposes a `reset()` to clear all singletons; call it in
  `setUp`/`tearDown` when testing through the DI layer.
- **`analysis/type_predicates.dart`** holds `isTypeNamed` and `hasSupertypeNamed`, the supertype
  walk both commands use to tell a widget from a value object. Each feature carried its own copy
  until 0.7.1, and the two bodies were identical: a disagreement between them would have meant
  `analyze` and `isolate` counting different trees for one scope.
- **`loggor/logger.dart`** provides `SpmLogger` for stdout/stderr. Use it instead of `print`.

## Entry points

- `lib/spm.dart` is the supported public import. It exports `SpmState`; all other implementation
  libraries live under `lib/src/`.
- `bin/spm.dart` → `lib/src/runner.dart` (`SpmRunner`, a `CommandRunner` with the feature `Command`
  subclasses registered).
- Each feature's `presentation/` contains one `Command` subclass wiring CLI args to use cases via
  the feature's DI singleton.

## Error handling

`Either<Failure, T>` is used throughout the data and domain layers (`Left` = error, `Right` =
success). Data sources may throw domain-specific exceptions; repositories translate those into
typed failures. Presentation commands fold results and return a non-zero status on failure, and
`bin/spm.dart` terminates the process with that returned status.

## Key dependencies

| Package | Role |
|---|---|
| `analyzer` | Dart AST parsing and semantic resolution. |
| `dartz` | `Either` type for functional error handling. |
| `vm_service` | Connect to the Dart VM to collect profiler events. |
| `web_socket_channel` | WebSocket transport to the VM Service. |
| `args` | CLI argument parsing. |
| `path` | Cross-platform path utilities. |
