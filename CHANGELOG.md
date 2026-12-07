# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.0] - 2026-12-07

### Added

- The `net8.0` and `net10.0` assets are marked trimmable and Native-AOT compatible (`IsTrimmable` / `IsAotCompatible`), so trimmed and AOT-published apps use the package without trim warnings. (#828)
- Ship a `net11.0` build of the package and run the unit tests on .NET 11. (#819)

### Fixed

- The `net462` and `netstandard2.0` assets now declare every parameter `T?`, the same nullable annotations the `net8.0` and `net10.0` assets already had, so nullable-enabled consumers get the same flow analysis on every target framework. (#730)
- The NuGet package no longer asks you to accept its MIT licence when you install it. (#790)

### Documentation

- Every public method now has a compiled `<example>` in its XML documentation, shown in IntelliSense and on the API site. (#831)

### Internal

- The hand-written AOT smoke console app is gone; the Native AOT check now runs the whole unit suite through `Tests.Aot` instead. (#158)
- Multi-target projects no longer use implicit or global usings; every source file declares the `using` directives it needs on every target framework. (#695)
- The package takes its authors, copyright line and repository type from the shared `Directory.Build.props`, and every project builds with its `latestMajor` language version instead of a per-project `latest` override. (#731)
- The public API is now tracked in `PublicAPI.Shipped.txt` / `PublicAPI.Unshipped.txt`, and packing fails on a binary-breaking change against the last published version (0.3.0). (#827)

## [0.3.0] - 2026-05-30

### Added

- Real README with installation, Quick Start, API reference table, and
  build instructions (replaces the inherited template stub).
- This CHANGELOG, seeded from git tag history.
- `<RepositoryUrl>` / `<RepositoryType>` package metadata per the
  fleet-wide CI1 canonical (NuGet quality).
- Explicit `<FileVersion>` (`<Version>` with any prerelease or build
  suffix stripped, plus `.0`) so file-version metadata tracks every release.
- D8 release-time docs-build verification via the canonical
  `verify-docs-build` job — a docs failure now blocks `publish-nuget`
  instead of landing after the package is already on NuGet.
- D6 versions.json preservation guard in `docfx.yaml` — prior
  versioned docs are no longer wiped on a release.
- T1 coverage report published under `docs/coverage/` on every release.
- T3 Stryker mutation-testing workflow scaffolded.
- S1 CodeQL `security-extended` query suite enabled.
- CI2 GitHub Actions ecosystem added to Dependabot.
- A1 PublicApiAnalyzer scaffolding (analyzer is dormant until per-repo
  Shipped.txt baseline is populated at the next release prep).

### Changed

- `<TargetFrameworks>` collapsed onto a single line (CLAUDE.md rule —
  the canonical CI grep parses this and breaks on multi-line).
- `<PackageProjectUrl>` corrected from
  `Wolfgang.Extensions.IEquatable` (the package id) to
  `IEquatable-Extensions` (the actual repo name).
- `<AssemblyVersion>` switched from the 3-part `1.0.0` form to the
  explicit 4-part `1.0.0.0` form. SDK accepts both; explicit 4-part is
  the canonical, unambiguous binding identity.
- `<Nullable>enable</Nullable>` hoisted into `Directory.Build.props`
  (scoped to SDK-style C# projects so legacy / F# projects are not
  affected).
- Canonical re-sync of protected config + workflow files (C1 drift).

### Fixed

- `<AssemblyVersion>` was previously dropped by an earlier canonical
  C4 fanout, leaving the SDK to derive it from `<Version>`. That broke
  binding-identity stability between minor/patch releases on .NET
  Framework consumers. The explicit pin is restored here so future
  bumps keep the same `AssemblyVersion=1.0.0.0` until a deliberate
  breaking-API release.

## [0.2.0] - 2026-05-01

### Added

- Initial published release of the `IsInSet` / `IsNotInSet` /
  `NotEqual` extension method family across `net462`,
  `netstandard2.0`, `net8.0`, and `net10.0`.

[Unreleased]: https://github.com/Chris-Wolfgang/IEquatable-Extensions/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/Chris-Wolfgang/IEquatable-Extensions/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/Chris-Wolfgang/IEquatable-Extensions/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/Chris-Wolfgang/IEquatable-Extensions/releases/tag/v0.2.0
