# Implementation roadmap

**Repository:** `flessan/uninstall`  
**Product name:** `uninstall`  
**Goal:** a fast, lightweight desktop uninstaller for Windows, Linux and macOS, with native package-manager integration and conservative, recoverable leftover cleanup.

This roadmap follows the static audit in [CROSS_PLATFORM_AUDIT.md](CROSS_PLATFORM_AUDIT.md). It is deliberately staged: the current Windows implementation contains substantial behavior and must remain usable while the cross-platform foundation is built.

## Product constraints

- One desktop application for Windows, Linux and macOS.
- No browser-based shell, embedded WebView, Electron or Tauri for the main UI.
- Prefer a native-rendered UI with low startup and idle resource use.
- Native OS/package-manager behavior is authoritative for uninstalling installed packages.
- User documents, app data and configuration must not be removed automatically.
- No telemetry, account, cloud service or mandatory background daemon.
- The first cross-platform release is an uninstaller, not a general-purpose PC optimizer. Port secondary cleanup/monitoring tools only when there is a safe equivalent on each platform.

## Milestone status

| Milestone | Status | Deliverable |
|---|---|---|
| 0. Static audit | Done in docs branch | Source audit and architecture recommendation |
| 1. Identity and repository hygiene | Not started | Product identity is `uninstall`, repository stays `flessan/uninstall`, upstream credit and user-data migration preserved |
| 2. Shared domain contracts | Not started | Platform-neutral app model and operation contracts, tested without OS dependencies |
| 3. Windows backend isolation | Not started | Existing Windows behavior behind backend interfaces; no feature regression |
| 4. Desktop UI migration spike | Not started | Measured Avalonia prototype, then incremental WPF-to-Avalonia migration decision |
| 5. Linux backend | Not started | Package inventory and uninstall for a documented initial distro/package set |
| 6. macOS backend | Not started | App bundle and Homebrew inventory/uninstall with conservative cleanup |
| 7. Cross-platform CI and packaging | Not started | Native builds/tests and separate release artifacts for all supported OS targets |
| 8. Performance and feature expansion | Not started | Benchmarks, startup/scan optimization and carefully selected secondary features |

## Milestone 0 — static audit

**Status: completed as documentation only.**

Evidence and limitations are recorded in [CROSS_PLATFORM_AUDIT.md](CROSS_PLATFORM_AUDIT.md). No runtime code was changed and no test suite was executed during that audit.

## Milestone 1 — identity and repository hygiene

### Scope

- Use `uninstall` as the app/product name in user-facing metadata.
- Keep the repository and remote as `flessan/uninstall`.
- Remove stale Unravel/upstream release URLs from project-owned README, website, badges and workflows as project-owned release destinations become available.
- Keep upstream attribution and the existing MIT license notice intact.
- Rename internal namespaces, assemblies, solution/project files and assets only where that is safe and does not create unnecessary churn before the architecture work.
- Preserve existing Windows settings, logs, backups, quarantine and install-tracker data. If storage paths change, implement a one-time migration or backward-compatible lookup before changing the old path.
- Clearly label the current version as Windows-only until the cross-platform backends exist.

### Acceptance criteria

- App title, About metadata, package metadata and project documentation use `uninstall`.
- Repository URL remains `https://github.com/flessan/uninstall`.
- No release/download link points to the upstream author's release repository as if it belonged to this project.
- Existing MIT notice and upstream attribution remain present.
- Existing user data is still discoverable and restorable after upgrade.
- Windows build and tests still pass.

## Milestone 2 — shared domain contracts

### Scope

Design the smallest contracts needed by the first common workflow:

- Installed application record: stable platform identifier, display name, publisher/vendor, version, install source, scope, install location (when known), capabilities and metadata.
- Inventory provider: list applications, refresh, cancellation and source-level errors.
- Uninstall executor: preview/describe command, execute native uninstall and return a structured result with exit status/restart requirement.
- Leftover candidate: exact location, ownership evidence, category, confidence, risk flags, explanation and recoverability.
- Leftover scanner: scoped scan with progress and cancellation.
- Cleanup planner/executor: user-approved exact candidate list, preview, backup/quarantine and structured per-item outcome.
- Recovery provider: list and restore backups/quarantined items.
- Verification provider: check package presence and selected leftover status.
- Capability description: explicitly advertise supported features and unavailable operations per backend.

Keep interfaces small. Do not abstract settings, process execution, filesystems or package managers more than the implementations require. No shared model should reference `Microsoft.Win32`, WPF, Win32 P/Invoke, Linux shell commands or macOS-specific types.

### Acceptance criteria

- Shared domain project targets a cross-platform .NET target.
- Domain unit tests run on Linux CI without loading Windows assemblies.
- Windows-specific implementation remains in its current project until the next milestone.
- The app list and uninstall result can be represented without OS-specific types.
- Cancellation, failure, partial success and reboot/restart requirements are modeled explicitly.

## Milestone 3 — isolate the Windows backend

### Scope

- Move or wrap Registry/MSI/AppX/WinGet/service/task/autorun/native logic under a Windows-specific backend.
- Reuse existing code where possible rather than rewriting it.
- Preserve the existing safe defaults, preview, registry backup, quarantine, task export, verification, activity log and critical-item guards.
- Keep Windows-only pages/features behind capability checks.
- Keep the existing Windows tests and add adapter contract tests.
- Do not migrate the UI in this milestone unless a small compatibility change is strictly required.

### Acceptance criteria

- Windows inventory and uninstall flows behave the same as before the refactor.
- Existing tests pass; new tests prove the backend conforms to shared contracts.
- No Windows registry/native dependency is loaded by shared domain code.
- The app can distinguish an unsupported feature from an operation that failed.
- Windows data folders are backward compatible.

## Milestone 4 — desktop UI migration spike

### Default candidate

Avalonia is the default candidate because it supports desktop Windows, Linux and macOS, keeps the project in C#/.NET and offers a XAML model familiar to the current WPF app. It is not a drop-in WPF replacement.

### Scope

Before migrating all screens, build a small prototype containing:

- app startup and main window,
- navigation and app list,
- search/filter,
- loading/empty/error states,
- theme and DPI scaling,
- asynchronous refresh and cancellation,
- one safe uninstall-preview flow using a mock backend.

Measure release cold-start time, idle memory, publish size and responsiveness on the available OS. Confirm no WebView is used for the main UI. Compare with the current WPF baseline on Windows.

If Avalonia fails a material requirement, document a short comparison with a native-rendered alternative such as Slint before committing to a different full rewrite. Do not silently switch frameworks mid-migration.

### Acceptance criteria

- A documented framework decision based on an actual runnable prototype.
- No embedded WebView in the application shell.
- Keyboard navigation and readable scaling work.
- Mock backend drives the same UI workflow without platform-specific code.
- Existing WPF app remains available until the new app is feature-usable.

## Milestone 5 — Linux backend

### Initial supported sources

Treat these as distinct sources and report their availability independently:

- Debian/Ubuntu: dpkg/apt.
- Arch Linux: pacman.
- RPM distributions: rpm database and the relevant dnf/zypper frontend.
- Flatpak.
- Snap.
- AppImage detection as a portable application type.

The first implementation may choose a smaller, explicitly documented subset. Do not claim support for every distribution just because the UI starts on Linux.

### Safety and behavior

- Inventory through package metadata and desktop entries where appropriate.
- Uninstall through the native package manager; never manually remove package-managed files.
- Use argument-safe process APIs, never string concatenation through a shell.
- Show package ID, source, scope and dependency-impact warnings before execution.
- Leave dependencies to the package manager unless the user explicitly selects a supported package-manager operation.
- Treat user data/config/cache as separate cleanup candidates, opt-in and backed up/quarantined when feasible.
- Respect non-root operation and request authentication/elevation only when needed.
- Avoid assuming every Linux desktop has the same trash, portal, polkit or service manager.

### Acceptance criteria

- At least one documented Linux distribution/source has native inventory, uninstall and integration tests.
- Additional package sources have individual capability flags and tests.
- Tests use disposable packages/containers/VMs or mocked package-manager executables, never the development host's installed packages.
- Unknown distributions degrade gracefully and never trigger guessed removal commands.

## Milestone 6 — macOS backend

### Initial supported sources

- `.app` bundles and bundle identifiers.
- Installer receipts through `pkgutil`.
- Homebrew formulae and casks.
- Login items and LaunchAgents/LaunchDaemons as a separate, advanced capability.

### Safety and behavior

- Distinguish user-owned app bundles from system applications and shared frameworks.
- Use Homebrew to uninstall Homebrew-owned packages.
- Use installer receipts as evidence, not permission to delete every matching path.
- Do not remove user documents or app support data by default.
- Handle login items and launch services separately from app removal.
- Request authorization only for system-level changes.

### Acceptance criteria

- App bundle inventory/uninstall works for user-owned test fixtures.
- Homebrew inventory/uninstall is tested when Homebrew is present, with a mocked path for CI.
- System apps, shared frameworks and ambiguous paths are protected.
- Receipt-based cleanup is previewed and backed up/quarantined where possible.
- Native macOS integration tests run on a macOS runner.

## Milestone 7 — cross-platform CI and packaging

### Scope

- Use a native runner per OS: Windows, Ubuntu and macOS.
- Build shared projects on all runners.
- Run domain/unit tests on all runners.
- Run platform tests on their matching OS only.
- Publish separate OS/architecture artifacts with checksums and clear system requirements.
- Keep signing/notarization/package-manager publication separate from basic build success.
- Do not advertise a target architecture until its artifact has actually been built and tested.

### Acceptance criteria

- CI matrix reports independent build and test results for each supported OS.
- A failure on one platform is visible and blocks a release claiming that platform.
- Release notes list tested OS versions and known limitations.
- Artifacts are reproducible enough to compare checksums from the same release build.

## Milestone 8 — performance and feature expansion

Prioritize the first workflow before porting secondary utilities.

### Performance work

Measure before optimizing:

- cold start to interactive window,
- cached inventory display time,
- full inventory refresh time,
- scan duration by scan mode and number of applications,
- idle and peak memory,
- UI responsiveness during scans.

Then improve lazy loading, caching, bounded concurrency, filesystem traversal, package-manager calls and cancellation based on measurements. Do not run broad filesystem scans at startup.

### Secondary feature decision

For every current Windows-only feature, choose one:

1. implement a safe native equivalent on each OS,
2. keep it available only on Windows and label that accurately,
3. defer it or remove it only after documenting the reason.

Do not port Windows Registry cleanup, WinGet, Windows history cleaning, Hunter mode or Win32 performance monitoring as fake cross-platform abstractions.

## Release gate

A release may be called cross-platform only when:

- the shared app builds on the claimed OSes,
- the platform backend on each claimed OS has native integration tests,
- safe uninstall and recovery flows pass on each claimed OS,
- platform-specific critical locations are protected,
- package-manager operations are tested without touching developer machines,
- docs accurately list supported distributions/versions and remaining limitations.

Until then, describe the project as a Windows application with cross-platform work in progress.
