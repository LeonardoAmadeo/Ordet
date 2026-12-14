# Changelog

All notable changes to Ordet will be documented in this file.

## [0.2.0] - 2026-12-14

### Stabilization Release

Ordet leaves beta. The command, file formats, settings, and data locations
introduced during the beta remain compatible; there is no migration step.

#### Highlights

- The welcome screen shows `v0.2.0` without a beta label; the `About` row
  reports the same version.
- Dependency refresh: crossterm 0.29, base64 0.23, time 0.3.55, dirs 7,
  winreg 0.56, signal-hook 0.4, regex 1.13, unicode-segmentation 1.14, and
  current releases of the remaining direct and transitive dependencies.
- Saves now fsync the parent directory after the atomic rename on Unix,
  closing the window where a crash could resurrect the previous file.
- Minimum supported Rust version is declared as 1.88 and checked in CI.
- CI builds against the committed lockfile (`--locked`) on macOS, Linux, and
  Windows, with a dedicated MSRV job.

#### Known Limitations

- Printing, mail merge, and macros are not implemented.
- The interface is English-only. Welcome-screen and file-browser translations
  exist for Indonesian, Spanish, and French, but the language row stays hidden
  until every surface is localized.
- Linux and Windows are covered by automated PTY and ConPTY smoke tests;
  interactive testing on those platforms remains community-driven.

## [0.1.1] - 2026-11-26

### Fixes

- Preserve save ordering and document fidelity when edits, autosave, and
  explicit saves overlap.
- Split the application, component, and editor-buffer layers into focused
  modules without changing behaviour.
- Publish prebuilt binaries for macOS, Linux, and Windows from the release
  workflow.
- Fix the Rust 1.100 `clippy::manual_checked_ops` lint.

## [0.1.0] - 2026-10-20

### Initial Release

Ordet is a distraction-free, terminal-first word processor built in Rust.

#### Highlights

- **Keystroke fidelity:** every keystroke inserts exactly what was typed, with
  no background rewriting and no unsolicited changes.
- **Classic command chords:** `Ctrl-K` and `Ctrl-O` prefixes sit alongside
  modern arrow-key movement and selection.
- **Tiled windows:** up to four pages on screen, each with its own title row
  and margin ruler.
- **Retro palettes:** built-in themes, including the Amber phosphor preset
  (`#AA5500`) and a monochrome paper preset.
- **Focused panels:** content-sized cards for Help, Notes, Word Stats,
  Settings, Revisions, Pages, and Workspace.
- **Local and private:** no network requests; drafts stay on the machine.

#### Platforms

- macOS: primary development platform, fully tested.
- Linux: Ubuntu CI build and test; interactive X11/Wayland smoke testing is
  pending.
- Windows: experimental, with a native CI build and test; interactive Windows
  Terminal smoke testing is pending.

#### Notes

- Keep backups during beta testing. Autosave, crash recovery, Trash, and
  revision restore are designed to protect work.
- Not yet implemented: printing, mail merge, and macros.
- Interface translations are available for English, Indonesian, Spanish, and
  French.
