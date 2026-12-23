# Cross-platform readiness audit

**Repository:** `flessan/uninstall`  
**Audit date:** 2026-12-23  
**Scope:** source/configuration review for Windows, Linux and macOS desktop support, performance direction, safety boundaries and rebrand readiness.

> This is a static repository audit. No build, automated test suite, destructive operation or OS-level integration test was run as part of this review. Numbers below are claims recorded in the repository's own documentation, not new benchmark results.

## Executive summary

The current codebase is a substantial Windows uninstaller, not yet a cross-platform application. Its UI, project target frameworks, inventory model, cleanup engine, native calls and CI/release workflows are Windows-specific.

The existing Windows implementation is worth preserving. A full rewrite would discard a sizeable feature set and a test suite reported as 304 tests. The recommended route is to introduce a platform-neutral application/domain layer, move the current Windows implementation behind a Windows backend, add Linux and macOS backends, and migrate the desktop UI from WPF to Avalonia.

The first cross-platform release should focus on the core uninstaller workflow: inventory, native uninstall, conservative leftover detection, review/preview, backup or quarantine, restore and activity history. Windows-only extras such as WinGet, Hunter mode, registry tools, Windows history cleaners, performance monitoring and secure free-space wiping should remain Windows-only or be deferred until there is a concrete cross-platform equivalent.

## Findings

| Area | Current state | Finding |
|---|---|---|
| App UI | WPF / XAML | Windows-only. The main window and pages are coupled to WPF controls, resources, converters and Windows-specific UX. |
| Target framework | `net8.0-windows10.0.19041.0` | Both Core and App declare a Windows target. Tests use the same Windows target. |
| Installed-app inventory | Windows Registry | `ProgramInventory` reads HKLM/HKCU, 32/64-bit registry views, Windows Installer records and Windows user SIDs. |
| Uninstall execution | Windows command conventions | Handles registered uninstall strings, MSI command correction and Windows Installer exit codes. |
| Leftover detection | Windows-specific | Scans registry roots, services, scheduled tasks, Windows paths, shortcuts and install-tracker records. |
| Removal and recovery | Windows-specific | Registry export, scheduled-task export, Windows Recycle Bin operations and Windows path protections are built into the current flow. |
| Native APIs | Win32 DLL imports | The native layer imports `shell32.dll`, `shlwapi.dll`, `advapi32.dll`, `kernel32.dll` and `user32.dll`. |
| Package manager | WinGet | No Linux package-manager or macOS package-manager adapter exists. |
| CI | Windows runner | The main CI workflow runs only on `windows-latest`. |
| Release | Windows x64 | The release workflow publishes a self-contained `win-x64` executable and ZIP only. |
| Tests | Windows-only suite | The test project targets Windows; the E2E scripts use PowerShell and Windows UI Automation. The report documents tests on Windows 11, not real Linux/macOS coverage. |
| Branding | Unravel / upstream identity | App metadata, window title, icon resources, README, changelog, site metadata, canonical URL, download links and `llms.txt` still use Unravel/upstream identity. |
| License | MIT | The current license notice names Mahdi Hasan Shuvo. Rebranding must preserve the original MIT notice and attribution; add a separate copyright notice for new Flessan-authored contributions rather than replacing the existing notice. |

### Important source references

- [Core project file](../src/Unravel.Core/Unravel.Core.csproj) and [App project file](../src/Unravel.App/Unravel.App.csproj): Windows target frameworks and WPF.
- [ProgramInventory.cs](../src/Unravel.Core/Programs/ProgramInventory.cs): Registry-based inventory and Windows Installer records.
- [ProgramActions.cs](../src/Unravel.Core/Programs/ProgramActions.cs): MSI, Windows Installer and Windows command handling.
- [LeftoverScanner.cs](../src/Unravel.Core/Leftovers/LeftoverScanner.cs), [ScanTarget.cs](../src/Unravel.Core/Leftovers/ScanTarget.cs) and [LeftoverRemover.cs](../src/Unravel.Core/Leftovers/LeftoverRemover.cs): Windows-specific discovery and deletion.
- [SafetyEngine.cs](../src/Unravel.Core/Safety/SafetyEngine.cs): Windows registry, services and system-path protection rules. These rules must not be reused as generic Linux/macOS protections.
- [NativeMethods.cs](../src/Unravel.Core/Native/NativeMethods.cs): direct Win32 DLL imports.
- [CI workflow](../.github/workflows/ci.yml) and [release workflow](../.github/workflows/release.yml): Windows-only build/test/release.
- [Website](../site/index.html) and [LLM project summary](../site/llms.txt): upstream name, author, URLs and Windows-only positioning remain.

## Performance baseline

The README reports, on one Windows test PC with 113 installed programs:

- Inventory load: 35 ms.
- Leftover scans: approximately 0.3 s (Safe), 0.5 s (Moderate) and 1.5 s (Advanced).
- Install-tracker snapshot: approximately 11 s for around 900,000 files and 470,000 registry keys.

These are repository-reported measurements, not independently reproduced in this audit, and they do not establish Linux/macOS performance.

For a fast cross-platform build:

1. Load the application shell and cached inventory first; refresh in the background.
2. Do not run disk-wide scans, duplicate hashing or live system monitoring during startup.
3. Query native package managers in bounded parallel tasks, support cancellation, and show per-source progress.
4. Scan only known application data locations and metadata-linked paths. Avoid broad recursive disk searches by default.
5. Keep elevation out of startup; request administrator/root privileges only for an operation that needs them.
6. Keep the app event-driven and avoid a permanent background daemon for the first release.

## Recommended architecture

Use an Avalonia desktop shell and separate platform backends behind a small, stable contract.

```text
src/
  Uninstaller.App/                 # Avalonia UI; shared across desktop OSes
  Uninstaller.Domain/              # platform-neutral models and use cases
  Uninstaller.Platform.Windows/    # existing Windows logic, isolated behind interfaces
  Uninstaller.Platform.Linux/      # distro/package-manager adapters
  Uninstaller.Platform.MacOS/      # app bundles, package receipts and launch items
  Uninstaller.Infrastructure/      # settings, logs, cache, backup/quarantine
tests/
  Uninstaller.UnitTests/
  Uninstaller.PlatformTests/
```

The boundary should describe operations, not expose OS implementation details. For example: list installed applications, inspect an application, uninstall it, find related leftovers, preview a cleanup, back up/quarantine selected items, restore and verify.

Avalonia is recommended for the first migration because it is a .NET cross-platform UI framework with its own renderer, supports desktop Windows/macOS/Linux, and has an XAML development model familiar to WPF developers. It is not a drop-in WPF replacement: views, styles, controls and platform services still need migration. See the [Avalonia overview](https://docs.avaloniaui.net/docs/welcome), [supported platforms](https://docs.avaloniaui.net/docs/supported-platforms) and [WPF getting-started guidance](https://docs.avaloniaui.net/docs/get-started).

A Rust + Slint implementation is a valid alternative when a smaller runtime/resource footprint is the dominant goal. Slint supports Windows, macOS and Linux desktop builds and describes lightweight native UI as a design goal. However, moving the existing C# inventory, scanner, safety engine, tracker and 304-test suite to Rust would be a much larger rewrite. See [Slint desktop support](https://slint.dev/desktop) and [Slint FAQs](https://slint.dev/faqs).

Tauri is not the first recommendation for this application because its UI is HTML rendered in a system WebView. It can produce small desktop packages by using the OS WebView, but it does not meet a strict no-WebView/native-renderer preference. See [Tauri architecture](https://tauri.app/concept/architecture/).

## Platform backend responsibilities

### Windows

Preserve the existing implementation first, then isolate it:

- Registry / MSI / ARP inventory and uninstall commands.
- MSIX/AppX and WinGet support.
- Registry, services, scheduled tasks, startup entries and Windows-specific leftovers.
- Existing backup, quarantine and verification behavior.
- Windows-only features can remain visible only on Windows until alternatives exist.

### Linux

Use package-manager metadata as the source of truth. Implement adapters incrementally for the distributions actually supported:

- APT/dpkg, pacman and RPM-based managers (dnf/zypper) for native packages.
- Flatpak and Snap as independent package sources.
- AppImage as a separately detected portable application type.
- XDG application entries and user data/config/cache locations for related leftovers.

Never remove dependencies or package-owned files by manually deleting their paths. Let the native package manager handle dependencies and package file removal. Cleanup of user data should be a separate, opt-in preview.

### macOS

Treat app bundles, installer receipts and package-manager installations as distinct application types:

- `.app` bundles and bundle identifiers.
- Installer receipts queried through `pkgutil`.
- Homebrew formulae and casks.
- User and system LaunchAgents/LaunchDaemons and login items, with strict ownership checks.

Do not blindly delete all files that share an application name. System locations, shared frameworks, launch services and user documents need explicit protections and review.

## Safety requirements for every platform

- The native package manager or installer is the primary uninstall authority.
- A leftover is only a candidate until its relationship to the selected application is evidenced.
- System-critical locations and shared dependencies are blocked by backend-specific policy, not by UI-only checks.
- Never preselect low-confidence or ambiguous items.
- Show an exact deletion preview before cleanup.
- Back up or quarantine recoverable data and make restore available.
- Verify uninstall and cleanup results after the operation.
- Record actions, failures and recovery metadata locally; no telemetry or account is required.
- Do not request elevation at launch. Escalate per action and explain why.

## Rebrand checklist

The intended public identity is **Uninstaller** under `flessan/uninstaller`. Before calling the project cross-platform, update:

- Repository name and About description.
- Solution, project, namespace, assembly and product names.
- Window title, About page, assets, icons and screenshots.
- README, changelog, contributing guide, security policy and docs.
- Website title, description, Open Graph metadata, canonical URL, author/attribution, sitemap and `llms.txt`.
- Release badge, download links, workflow artifact names and release notes.
- Settings, log, backup, quarantine and install-tracker folder names. Preserve and migrate existing `%LOCALAPPDATA%\\Unravel` data on Windows so a rebrand does not orphan users' backups.
- All external links that still point to the upstream author's repository or website.

Preserve the MIT license and its existing copyright line. Do not imply the original author authored Flessan's new work, and do not remove the upstream attribution.

## Suggested implementation order

1. **Rebrand and stabilize names.** Rename the GitHub repository to `flessan/uninstaller` through Repository Settings, update internal product identity and preserve a migration path for existing Windows data.
2. **Extract contracts.** Define platform-neutral application, uninstall result, leftover candidate, risk, preview, backup and verification models. Add tests for the contracts.
3. **Isolate Windows.** Move the current Windows implementation behind the new backend interface without changing its behavior. Keep the existing Windows test suite green.
4. **Build the shared Avalonia shell.** Port the main navigation and core uninstall workflow; expose platform capabilities rather than displaying unsupported Windows-only pages everywhere.
5. **Add Linux backend.** Start with one native package-manager path plus Flatpak, then expand to pacman, RPM and Snap after integration tests exist.
6. **Add macOS backend.** Start with .app inventory/uninstall and Homebrew casks; add installer receipts and login-item cleanup with dedicated tests.
7. **Expand CI and releases.** Build/test on Windows, Ubuntu and macOS runners; publish OS-specific artifacts and document exact tested OS versions.
8. **Revisit secondary features.** Port monitoring, cleaners, duplicates and secure deletion only when there is a safe, meaningful per-platform implementation.

## Audit conclusion

Do not rename the current Windows implementation and describe it as "all OS". The correct migration is an application architecture with shared UX and domain contracts plus independent, tested native backends. Preserve the current Windows engine as the first backend, reduce the first cross-platform milestone to uninstall + safe recovery, and grow platform coverage one backend at a time.
