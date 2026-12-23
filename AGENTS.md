# AGENTS.md

## Project identity

- Repository: `flessan/uninstall`.
- Product name: `uninstall` (use this exact name in the app and project documentation unless the maintainer explicitly changes it).
- Keep the GitHub repository name and remote as `flessan/uninstall`. Do not rename it to `uninstaller`.
- The project is evolving from a Windows-only application into a fast, native-feeling desktop uninstaller for Windows, Linux and macOS.
- The current codebase is derived from the MIT-licensed Unravel project. Preserve the existing MIT license and upstream copyright notice. Add a separate notice for new contributions; do not erase or misattribute upstream work.

## Read before changing code

1. `docs/CROSS_PLATFORM_AUDIT.md` — evidence-based audit of the current Windows-only code and recommended architecture.
2. `docs/IMPLEMENTATION_ROADMAP.md` — milestone order, scope and acceptance criteria.
3. `README.md`, `docs/TEST_REPORT.md` and the relevant source files for the feature being changed.

Treat the audit as a starting point, not as proof that every documented feature or test is currently correct. Verify assumptions against the source and current build before modifying them.

## Non-negotiable working rules

- Work on the current feature branch. Do not commit directly to `main`, merge the branch, force-push, or rewrite shared history.
- Do not change the repository name, Git remote, visibility, license, or release settings.
- Keep changes small, reviewable and focused on one milestone at a time.
- Do not perform a giant rewrite. Do not delete the existing Windows implementation until an equivalent Windows backend is implemented, tested and wired into the shared application.
- Do not silently drop existing Windows features. Mark Windows-only capabilities explicitly and keep them available on Windows while cross-platform equivalents are absent.
- Do not claim Linux or macOS support until those backends build and pass native OS integration tests on their respective runners.
- Do not add telemetry, analytics, accounts, auto-updaters, background daemons, browser shells, Electron or Tauri as an unrequested dependency.
- Prefer a native desktop renderer. Avalonia is the default UI migration candidate because it allows reuse of the existing C#/.NET knowledge and XAML concepts. Validate the actual startup/resource footprint with a small spike before moving the full UI. Do not embed a WebView for the main app.
- Keep the implementation practical for a modest laptop: defer expensive scans, bound parallel work, support cancellation and avoid unnecessary always-on services.
- Do not add a dependency when a small standard-library implementation is sufficient. Explain any dependency that materially affects package size, startup or memory.
- Never use real user files, registry keys, installed packages or system locations in tests. Use temporary directories, isolated registry keys, mocked package managers and disposable fixtures.
- Never run destructive integration tests against the developer's real machine.
- Never add a `Co-authored-by` trailer or credit an AI agent as a co-author in commit messages.

## Architecture direction

Follow `docs/IMPLEMENTATION_ROADMAP.md`. The intended separation is:

- **Shared UI:** one desktop application and navigation model.
- **Domain:** platform-neutral application records, uninstall outcomes, leftover candidates, risk assessments, cleanup previews and verification results.
- **Platform backends:** Windows, Linux and macOS implementations that own native discovery, uninstall and OS-specific safety policy.
- **Infrastructure:** settings, cache, activity history, backups and quarantine with explicit migration support.

Keep platform-specific APIs inside their backend. Do not leak Windows Registry types, Win32 handles, WPF controls, Linux command syntax or macOS receipt types into shared domain contracts.

Use capability discovery rather than assuming every platform supports every feature. Examples: package-manager uninstall, app-bundle removal, registry cleanup, service management, startup entries and install tracking can have different availability and risk on each OS.

Do not create a generic abstraction that pretends all operating systems have the same filesystem, package model or cleanup semantics. Share user-facing concepts only where their behavior is genuinely equivalent.

## Safety requirements

Uninstalling and cleaning leftovers can destroy user data. Safety is more important than removing every possible file.

- Use the operating system's native package manager or registered uninstaller as the primary uninstall authority.
- Never manually delete package-managed files or dependencies behind the package manager's back.
- Treat application data, user documents, caches and configuration as separate cleanup categories. Keep user data by default.
- Never identify ownership from a folder name alone. Require evidence such as package metadata, bundle identifiers, install receipts, tracked changes or a verified executable path.
- Never select low-confidence or ambiguous candidates by default.
- Show the exact paths/packages to be changed before a destructive cleanup.
- Apply system-critical path protections in the relevant platform backend, not only in the UI.
- Never delete shared libraries, dependencies, system components, system services or another user's data based only on name similarity.
- Backup or quarantine recoverable data before removing it, and make restoration discoverable.
- Verify results after uninstall and cleanup. Report partial failures honestly.
- Request elevation only for the operation that needs it. Do not start the entire app as administrator/root.
- Do not end running processes or disable startup entries without an explicit user action.
- If ownership or safety cannot be established, keep the item and explain why.

### Platform-specific caution

- **Windows:** preserve Registry/MSI/WinGet/AppX behavior and all existing critical-key, critical-service and critical-path protections when extracting the current backend.
- **Linux:** use package managers for package removal; never `rm -rf` package-owned paths. Treat APT/dpkg, pacman, RPM, Flatpak, Snap and AppImage as distinct sources. User data cleanup remains a separate opt-in action.
- **macOS:** distinguish `.app` bundles, installer receipts and Homebrew packages. Do not assume every similarly named item belongs to the app. Handle LaunchAgents/LaunchDaemons separately and conservatively.

## Performance and UX requirements

- Show a usable window quickly; render cached inventory first when safe, then refresh asynchronously.
- Do not perform recursive whole-disk scans during startup.
- Default scans should focus on known application-owned locations. Deep scans must be explicit, cancellable and explain their scope.
- Bound concurrency for filesystem walks, hashing and package-manager queries.
- Keep long-running work off the UI thread and provide progress, cancellation and partial-result reporting.
- Avoid a permanent background daemon for the initial release.
- Measure cold startup, warm startup, inventory latency, scan latency and idle memory on each supported OS. Record machine/OS/runtime details; do not publish unrepeatable performance claims.
- Preserve keyboard accessibility, readable status and a predictable confirmation flow.

## Implementation workflow

For every milestone:

1. Inspect the current branch, diff and relevant source before editing.
2. State a short implementation plan tied to one milestone in the roadmap.
3. Make the smallest safe change that advances that milestone.
4. Add or update unit tests and OS-specific integration tests for changed behavior.
5. Run formatting, build and relevant tests. Run the full test suite when practical.
6. Inspect the final diff for accidental deletions, branding leftovers, unsafe commands, secrets and unrelated changes.
7. Update the roadmap and docs with what is actually implemented and tested.
8. Report completed work, exact commands/results, platforms tested, known limitations and the next milestone.

Do not mark a milestone complete because the code compiles on one OS. Use its acceptance criteria.

## Completion report format

At the end of a task, provide:

- **Changed:** important files and behavior.
- **Validation:** exact build/test commands and results.
- **Platform coverage:** OSes actually built/tested, not intended coverage.
- **Safety notes:** destructive paths added/changed and how they are protected.
- **Known gaps:** failures, skipped tests and unimplemented capabilities.
- **Next:** the next single roadmap milestone.

Do not say a feature is complete when it is only stubbed, mocked or documented.
