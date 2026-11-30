# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `scripts/release.py` prepares a release commit (version bump, dated changelog
  section) and `docs/RELEASING.md` describes the flow; unit tests run in CI
- Prettier formatting (`npm run format`, checked in CI)

## [1.2.7] - 2026-11-12

Includes the unreleased 1.2.6 changes.

### Added
- GNOME Shell 51 support
- Panel icon desaturation preference in the extension Preferences dialog
  (thanks @sunshinedaniel)

### Fixed
- No checkmark and a generic panel icon when the default browser is a hidden
  handler, e.g. the `userapp-Firefox-*.desktop` file Firefox creates when it
  makes itself the default. The real default is now listed and marked
- When duplicate `.desktop` files of one browser exist, the one that is the
  current default is kept, so it gets the checkmark and icon
- Switching browsers now also sets `application/xhtml+xml`, and assigns the
  secondary types (`https`, `text/html`, `application/xhtml+xml`) only when the
  browser declares them, matching GNOME Settings
- Applications that handle `http` links but are not web browsers (declared
  categories without `WebBrowser`) are no longer listed
- Keyboard focus is no longer lost when opening the menu: it is rebuilt only
  when the list of browsers changes instead of on every open
- Browsers are listed alphabetically; previously the current default moved to
  the top after every switch

### Changed
- `BrowserManager` is a GObject with `browsers-changed` and `default-changed`
  signals; the indicator and menu connect with `connectObject()` and clean up
  their own handlers
- Code cleanup for the extensions.gnome.org review guidelines: removed
  redundant checks, `try/catch` and comments, `constructor()` instead of
  `_init()`, no overrides of `show()`/`hide()`
- `metadata.json`: `version-name` instead of the `version` field, which
  extensions.gnome.org manages
- ESLint flat config (`eslint.config.js`) for ESLint 9/10, lint workflow for
  pushes and pull requests
- Release workflow no longer ships `gschemas.compiled`; actions updated
- Replaced outdated test scripts with `tests/run-tests.sh` (BrowserManager
  checks and a headless GNOME Shell smoke test)
- README describes the current `Gio.AppInfo` implementation; `xdg-utils` is no
  longer listed as a requirement

## [1.2.5] - 2026-06-13

### Changed
- Use `connectObject()` / `disconnectObject()` for all GObject signal
  connections (AppInfo/file monitors and the menu) so handlers are tracked
  against their owner and cleaned up reliably (extensions.gnome.org review)

## [1.2.4] - 2026-06-13

### Fixed
- `enable()` crashed with a `TypeError`: `initialize()` became synchronous (returns `string|null`) but `extension.js` still called `.then()` on the result — the extension failed to start
- Browser icons never displayed in the panel or menu: components read the removed `browser.icon` field instead of the new `browser.gicon` (`Gio.Icon`) provided by the `Gio.AppInfo` detection

### Changed
- Migrated browser detection and default-browser management from manual `.desktop` parsing and `xdg-settings` subprocesses to `Gio.AppInfo` (`get_all_for_type` / `set_as_default_for_type`) and `Gio.AppInfoMonitor` — fewer external dependencies and less code
- Menu now rebuilds on open (`open-state-changed`), so installed/removed browsers appear without restarting the Shell

### Removed
- Dead fallback `try/catch` in `indicator._setIconFromName` and the now-unused `Gio` import in `indicator.js`
- Unnecessary `async`/`await` around the now-synchronous `setDefaultBrowser()`

## [1.2.3] - 2026-05-05

### Fixed
- Duplicate Google Chrome in menu when both `google-chrome.desktop` and `google-chrome-stable.desktop` exist (added deduplication by display name)
- Panel icon now starts as generic `web-browser-symbolic` and updates to the actual default browser once detected (avoids showing a stale colored icon during async initialization)
- File monitor not detecting external browser changes (race condition in `getCurrentDefaultBrowser` was overwriting cached value before comparison)
- Race condition: `disable()` during async `initialize()` no longer crashes on null references
- Filter out `.desktop` files with `NoDisplay=true` or `Hidden=true`

### Changed
- Added `version` field to `metadata.json` for extensions.gnome.org compatibility
- `var` → `const` for `BrowserIndicator` export (ES6 module style)

## [1.2.2] - 2026-03-19

### Added
- Flatpak user-installed browser detection (`~/.local/share/flatpak/exports/share/applications`)
- Donatello donation link

### Fixed
- Duplicate browser detection: check by desktop file ID only (Flatpak browsers share `/usr/bin/flatpak` exec path, causing false duplicates)

### Changed
- Updated donation links: removed Ko-fi, PayPal, Payoneer; added Donatello
- README: Wayland-first restart instructions (X11 noted as GNOME 49 and earlier)

## [1.2.1] - 2026-02-20

### Fixed
- Rebuild menu after async browser detection completes so browsers appear in the list

## [1.2.0] - 2026-02-20

### Fixed
- Moved browser detection (`_detectBrowsers`) from constructor to `initialize()` — no I/O before `enable()` per GNOME review guidelines
- Used `Gio._promisify()` for `communicate_utf8_async` and `wait_check_async` instead of manual Promise wrappers
- Fixed `setDefaultBrowser()` now returns `boolean` — menu handler properly awaits result
- Replaced manual checkmark `St.Icon` with built-in `PopupMenu.Ornament.CHECK` API (GNOME HIG compliant)
- Removed global CSS overrides (`.system-status-icon`, `.popup-menu-item`, etc.) that affected all Shell elements
- Removed unnecessary `GLib.timeout_add` for menu close — `PopupMenuItem` handles this automatically

### Improved
- Added debounce (250ms) to file monitor callback to prevent redundant `xdg-settings` calls
- Reduced excessive logging — only errors and warnings are logged in production
- Cleaner code: removed unused imports (`St`, `GLib`, `Clutter` from menuBuilder.js)

### Added
- GNOME Shell 50 support (beta)
- GitHub Sponsors button (FUNDING.yml)
- User data directory scanning (`GLib.get_user_data_dir()`) for user-installed browsers

## [1.1.1] - 2026-01-02

### Fixed
- Changed `enable()` from async to sync (GNOME extensions guidelines compliance)
- File monitor signal now properly disconnected in `destroy()` (stored signal ID)
- Removed async handler in file monitor callback (prevents potential issues)
- Removed trailing whitespace in all source files
- Removed unused imports: `Main` from indicator.js, `GObject` and `Gio` from menuBuilder.js
- Fixed unused variable `id` in menuBuilder.js (changed to `[, item]` destructuring)
- Fixed inconsistent indentation in indicator.js
- Added missing newline at end of files

### Added
- ESLint configuration (`.eslintrc.json`) for code quality checks
- GitHub Actions workflow for automated releases on tag push

### Improved
- README.md restructured for better readability:
  - Added centered header with icon
  - Navigation links at top
  - Features displayed as table
  - Cleaner section organization
  - Removed redundant information

## [1.1.0] - 2024-11-22

### Fixed
- Replaced synchronous `GLib.spawn_command_line_sync()` with asynchronous `Gio.Subprocess` implementation
- Extension now complies with extensions.gnome.org guidelines (no sync subprocess calls)
- Removed duplicate `getCachedDefaultBrowser()` method definition

### Improved
- Cleaner logs: reduced noise from non-browser .desktop files
- Better error handling with informative messages
- Added fallback comments explaining expected behavior
- Removed unused variables (stderr)

### Changed
- `getCurrentDefaultBrowser()` now uses Promise-based async subprocess
- `setDefaultBrowser()` now uses async subprocess with `wait_check_async()`
- Parse errors for non-browser .desktop files are now silent

## [1.0.0] - 2024-11-21

### Added
- Initial release
- One-click browser switching from system panel
- Auto-detection of installed browsers
- Real-time icon updates
- File monitoring for external browser changes
- Support for Gnome Shell 45-49
