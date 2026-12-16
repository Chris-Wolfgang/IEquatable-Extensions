# Review flow map — IEquatable-Extensions

The thorough code review (`claude-sessions/standards/code-review.md`) uses this map. A **file pass** reads every file. A **flow pass** traces each flow below end to end, through every file it crosses, and checks the invariants listed against it. When a reviewer finds a flow that is missing, they add it here in the ledger PR.

The repository ships one package, `Wolfgang.Extensions.IEquatable` (`net462;netstandard2.0;net8.0;net10.0;net11.0`): the static class `IEquatableExtensions` with `IsInSet`, `IsNotInSet` and `NotEqual`. The public methods are grouped into flows by family, not one flow per overload. The library is small, so the source, tests and docs form one area.

## Areas

A file belongs to the first area whose pattern it matches.

| # | Area | Paths | Files | Lines (approx.) |
|---|---|---|---|---|
| 1 | library | `src/`, `tests/`, `benchmarks/`, `examples/`, `docs/`, `docfx_project/`, `changelog/`, `assets/`, root `*.md`, `LICENSE` | 86 | 9.9k |
| 2 | ci-build | `.github/`, `scripts/`, `.githooks/`, `.config/`, and the root build and config files (`Directory.Build.*`, `.editorconfig`, `.globalconfig`, `BannedSymbols.txt`, `global.json`, `*.slnx`, `coverlet.runsettings`, `.gitleaks.toml`, `.semgrepignore`, `.gitattributes`, `.gitignore`, `.template-version`) | 69 | 15.4k |

## Invariants

| Id | Name | Meaning |
|---|---|---|
| I1 | null-handling | A null `item` and null elements are ordinary values: a null item is in a set that holds null, and nothing throws for them. Only a null `set` argument (`params`, `IEnumerable`, `ICollection` overloads) throws `ArgumentNullException`. |
| I2 | equality-semantics | Every overload answers the same question for the same items. The fixed-arity overloads and `NotEqual` use `object.Equals(object, object)`; the `params` / `IEnumerable` overloads use `Enumerable.Contains`; the `ICollection` overloads use the collection's own `Contains` (and so its comparer, for example a `HashSet<T>`; ADR 0005). Any place these can disagree (a type whose `IEquatable<T>.Equals` and `Equals(object)` differ, a set with a custom comparer) is documented. |
| I3 | negation | `IsNotInSet` is exactly `!IsInSet` and `NotEqual` is exactly `!Equals` for every overload, including null and empty sets. |
| I4 | overload-binding | One to three items bind to the fixed-arity overloads, four or more to `params T?[]`, and a static `ICollection<T>` type to the `ICollection` overload (ADR 0004, ADR 0005). Adding an overload does not silently rebind existing call sites. |
| I5 | allocation | The call shapes `ZeroAllocationTests` documents as allocation-free stay so: fixed-arity and `NotEqual` for reference types, the `ICollection` overloads, `IEnumerable` over an `ICollection`, and `params` with an existing array. Benchmarks track the rest. |
| I6 | thread-safety | The methods are stateless (no static fields, no caches) and only read the set, so concurrent readers of one set get the single-threaded answer and leave it unchanged (`ConcurrencyTests`). |
| I7 | tfm-parity | Behaviour is the same on every target framework, OS and culture (`CultureInvarianceTests`, `cross-platform-differential.yaml`). `IsAotCompatible` / `IsTrimmable` are truthful. |
| I8 | api-stability | Every public-surface change is tracked in the `PublicAPI.*.txt` files (opt-in per project, ADR 0002), passes package validation against the baseline, and keeps AssemblyVersion pinned at 1.0.0.0 (ADR 0001). |
| I9 | fail-closed | A CI or release gate that cannot evaluate fails instead of passing. Coverage, mutation, fuzz, benchmark, differential and symbol gates read real results. |

## Flows

| Id | Flow | Path | Invariants |
|---|---|---|---|
| F1 | Fixed-arity membership | `IsInSet` / `IsNotInSet` with `t1`, `t1, t2`, `t1, t2, t3` → `object.Equals` per item, short-circuiting | I1 I2 I3 I4 I5 |
| F2 | Collection membership | `IsInSet` / `IsNotInSet` with `params T?[]`, `IEnumerable<T?>` and `ICollection<T?>` → null check on `set` → `Enumerable.Contains` / `ICollection<T>.Contains` | I1 I2 I3 I4 I5 I6 |
| F3 | NotEqual | `NotEqual(item, other)` → `object.Equals` | I1 I2 I3 I5 |
| F4 | Doc examples and docs site | XML `<example>` blocks and README → `Tests.DocExamples` (`DocExampleRotTests`) → `docfx_project/` → `docfx.yaml` → `Validate-DocsDeploy.ps1` | I7 I9 |
| F5 | Packaging, release and symbols | `Directory.Build.props` / `.targets` → pack → PublicAPI analyzers → package validation baseline → SourceLink (`sourcelink.yaml`) → `reproducible-build.yaml` (`REPRODUCIBLE-BUILD.md`) → `sbom.yaml` / `third-party-notices.ps1` → `release.yaml` → `published-symbols.yaml` and `debugger-step-into.yaml` against the published package | I7 I8 I9 |
| F6 | CI gates | `pr.yaml` stages and `build-pr.ps1` (`coverlet.runsettings`, `tfm-parity.ps1`, `normalize-trx.py`) → `stryker.yaml`, `fuzz.yaml` (`Tests.Fuzz` properties), `aot-smoke.yaml` (`Tests.Aot`), `benchmarks.yaml` / `pr-benchmarks.yaml`, `cross-platform-differential.yaml`, `build-all-versions.yaml`, `protected-files.yaml`, security scans (`codeql`, `semgrep`, `scorecard`, `actions-audit`, `license-audit`, `security-alerts`); repository tooling in `scripts/` and `.githooks/` | I9 I7 |
