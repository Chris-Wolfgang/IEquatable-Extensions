# Wolfgang.Extensions.IEquatable

A collection of extension methods for types that implement `IEquatable<T>` — concise membership checks (`IsInSet` / `IsNotInSet`) and a fluent `NotEqual` complement to `Equals`.

[![NuGet](https://img.shields.io/nuget/v/Wolfgang.Extensions.IEquatable.svg?logo=nuget&label=NuGet)](https://www.nuget.org/packages/Wolfgang.Extensions.IEquatable)
[![NuGet downloads](https://img.shields.io/nuget/dt/Wolfgang.Extensions.IEquatable.svg?logo=nuget&label=downloads)](https://www.nuget.org/packages/Wolfgang.Extensions.IEquatable)
[![PR build](https://img.shields.io/github/actions/workflow/status/Chris-Wolfgang/IEquatable-Extensions/pr.yaml?branch=main&label=PR%20build&logo=github)](https://github.com/Chris-Wolfgang/IEquatable-Extensions/actions/workflows/pr.yaml)
[![Release](https://img.shields.io/github/actions/workflow/status/Chris-Wolfgang/IEquatable-Extensions/release.yaml?label=release&logo=github)](https://github.com/Chris-Wolfgang/IEquatable-Extensions/actions/workflows/release.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![.NET](https://img.shields.io/badge/.NET-Multi--Targeted-purple.svg)](https://dotnet.microsoft.com/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/Chris-Wolfgang/IEquatable-Extensions)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/Chris-Wolfgang/IEquatable-Extensions/badge)](https://scorecard.dev/viewer/?uri=github.com/Chris-Wolfgang/IEquatable-Extensions)

---

## 📦 Installation

```bash
dotnet add package Wolfgang.Extensions.IEquatable
```

**NuGet Package:** [Wolfgang.Extensions.IEquatable](https://www.nuget.org/packages/Wolfgang.Extensions.IEquatable)

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## 📚 Documentation

- **GitHub Repository:** [https://github.com/Chris-Wolfgang/IEquatable-Extensions](https://github.com/Chris-Wolfgang/IEquatable-Extensions)
- **API Documentation:** https://Chris-Wolfgang.github.io/IEquatable-Extensions/
- **CHANGELOG:** [CHANGELOG.md](CHANGELOG.md)
- **Contributing Guide:** [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 🚀 Quick Start

```csharp
using Wolfgang.Extensions.IEquatable;

// Membership checks against a literal set of items
if (status.IsInSet("active", "pending"))
{
    // ...
}

if (statusCode.IsNotInSet(200, 201, 204))
{
    // ...
}

// Membership against an existing collection
var allowedRoles = new[] { "admin", "editor", "owner" };
if (currentRole.IsInSet(allowedRoles))
{
    // ...
}

// Fluent !Equals
if (lhs.NotEqual(rhs))
{
    // ...
}
```

All methods are pure: they return a `bool` and never mutate the input or the
set.

Equality semantics depend on the overload:

- **Single-pair overloads** (`IsInSet(T t1)`, `IsInSet(T t1, T t2)`, `NotEqual(T)`, ...)
  use `static object.Equals(object, object)`. That call boxes value types and
  uses `Object.Equals` virtual dispatch — it does **not** prefer the
  strongly-typed `IEquatable<T>.Equals(T)` overload. A future revision may
  switch to `EqualityComparer<T>.Default` to avoid both the boxing and the
  virtual call (tracked in [#721](https://github.com/Chris-Wolfgang/IEquatable-Extensions/issues/721)).
- **Collection overloads** (`params T[]`, `IEnumerable<T>`, `ICollection<T>`)
  use `Enumerable.Contains` / `ICollection<T>.Contains`, both of which route
  through `EqualityComparer<T>.Default`. That comparer **does** prefer
  `IEquatable<T>.Equals(T)` when `T` implements it.

---

## ✨ Features

The table below is a snapshot of the public API at the time of writing. For the
authoritative list (kept in sync with source on every release), see the
[API documentation](https://Chris-Wolfgang.github.io/IEquatable-Extensions/api/Wolfgang.Extensions.IEquatable.IEquatableExtensions.html).

### Methods

| Method | Description |
|--------|-------------|
| `IsInSet(T t1)` | True when `item` equals `t1`. |
| `IsInSet(T t1, T t2)` | True when `item` equals any of the two listed values. |
| `IsInSet(T t1, T t2, T t3)` | True when `item` equals any of the three listed values. |
| `IsInSet(params T[] set)` | True when `item` appears in the provided array. |
| `IsInSet(IEnumerable<T> set)` | True when `item` appears in the provided sequence. |
| `IsInSet(ICollection<T> set)` | True when `item` appears in the provided collection. Preferred when the call site already has an `ICollection<T>` — skips the `IEnumerable` enumerator boxing path. |
| `IsNotInSet(...)` | Negation of `IsInSet` for each of the same overloads. |
| `NotEqual(T other)` | Fluent `!Equals(other)` so equality chains read top-to-bottom. |

### Overload-set notes

- **Nullable annotations.** Every parameter is declared `T?` in every package
  asset (`net462`, `netstandard2.0`, `net8.0`, `net10.0`, `net11.0`), so
  nullability flows through the call site the same way whichever asset a
  consumer binds to. An
  unconstrained `T?` needs only C# 9; the compiler emits the nullable metadata
  itself, so the older frameworks need no runtime support for it.
- **Collection overload preference.** When the source is already an
  `ICollection<T>`, the `ICollection<T>` overload calls
  `ICollection<T>.Contains` directly — for types like `HashSet<T>` that's
  an O(1) hash lookup. When the source is an `IEnumerable<T>` the
  enumerable overload delegates to `Enumerable.Contains` (LINQ), which is
  O(N) and routes through `EqualityComparer<T>.Default`.

### Examples

```csharp
// HTTP status filter
var success = response.StatusCode.IsInSet(200, 201, 204);

// Reverse: anything but a known good code
var problem = response.StatusCode.IsNotInSet(200, 201, 204);

// Role check against a pre-built set
var allowed = new HashSet<string> { "admin", "editor" };
if (user.Role.IsInSet(allowed))
{
    // ...
}

// Replace `if (a != b)` with `if (a.NotEqual(b))` when the LHS reads
// awkwardly with a leading negation
if (currentVersion.NotEqual(supportedVersion))
{
    return Outdated();
}
```

---

## 🔏 Verify the build

- **Provenance and SBOM:** every release attaches a CycloneDX SBOM and a build-provenance attestation; see [SECURITY.md](SECURITY.md).
- **Rebuilding from source:** see [REPRODUCIBLE-BUILD.md](REPRODUCIBLE-BUILD.md) for the exact steps, a measured worked example (what a near-match looks like for v0.3.0), the release hash manifest, and how to report a discrepancy or share a verification result.

---

## 🎯 Supported Frameworks

This library targets:

- **.NET Framework:** 4.6.2
- **.NET Standard:** 2.0
- **.NET:** 8.0, 10.0, 11.0

See the [NuGet package page](https://www.nuget.org/packages/Wolfgang.Extensions.IEquatable/) for the authoritative per-TFM compatibility matrix.

**Test matrix.** Every pull request runs the test suite on five legs and all five must pass: Linux x64, Linux ARM64, Windows x64, Windows ARM64 and macOS ARM64. Windows x64 runs every target framework (the only leg with .NET Framework); Linux x64 runs .NET 5.0 and later; the three ARM64 legs run .NET 6.0 and later.

## Native AOT

This library is trim- and Native AOT-compatible. **.NET 10 is the lowest version on which Native
AOT is supported**: on every pull request the unit suite is compiled and run as a native binary
(`tests/Wolfgang.Extensions.IEquatable.Tests.Aot`). The .NET 8 build passes the trim/AOT analyzers but is not executed
natively, so Native AOT on .NET 8 is not a supported scenario.

## 🔍 Code Quality & Static Analysis

This project enforces **strict code quality standards** through **7 analyzers on every build, plus PublicApiAnalyzers once the API baseline files exist**, an `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` Release gate, and custom rules:

### Analyzers in Use

1. **Microsoft.CodeAnalysis.NetAnalyzers** — Built-in .NET analyzers for correctness and performance
2. **Roslynator.Analyzers** — Advanced refactoring and code quality rules
3. **AsyncFixer** — Async/await best practices and anti-pattern detection
4. **Microsoft.VisualStudio.Threading.Analyzers** — Thread safety and async patterns
5. **Microsoft.CodeAnalysis.BannedApiAnalyzers** — Prevents usage of banned APIs (see `BannedSymbols.txt`); the async-blocking bans in the shared list are inert here since the library is fully synchronous
6. **Meziantou.Analyzer** — Comprehensive code quality rules
7. **SonarAnalyzer.CSharp** — Industry-standard code analysis
8. **Microsoft.CodeAnalysis.PublicApiAnalyzers** — Tracks the public API surface via `PublicAPI.Shipped.txt` / `PublicAPI.Unshipped.txt`; surfaces additions/removals at compile time as a breaking-change review gate. `Directory.Build.props` references it only for a project that has those files, so it is active only once `src/Wolfgang.Extensions.IEquatable/` carries them ([#199](https://github.com/Chris-Wolfgang/IEquatable-Extensions/issues/199)).

---

## 🛠️ Building from source

```bash
git clone https://github.com/Chris-Wolfgang/IEquatable-Extensions.git
cd IEquatable-Extensions
dotnet restore
dotnet build -c Release
dotnet test  -c Release --no-build
```

Building this repository requires the .NET 11.0 SDK (or newer, pinned by `global.json`).
That is a build-tool requirement only: your own project can target any framework the
package ships for. The tests run against every framework the source supports.

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the development workflow, coding
conventions, and PR checklist.
