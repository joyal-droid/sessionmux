# Changelog

All notable changes to this project are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- The mini tray shows each account's state on its own avatar: an amber number for the steps
  waiting for your approval in that account, and a small clock when the account has reached its
  plan limit (in place of the red dot). The **⋯** button's number now counts only the requests
  that belong to no avatar in the tray.
- A click on an account in the mini tray opens that account's card beside the floating button
  instead of switching to its window at once: its name, what it needs from you, its latest
  sessions and a button that opens or switches to its window. Click the same account again to
  close the card, or **Full panel** (or **⋯**) for everything else.
- The account card shows that account's requests waiting for approval with **Allow** and **Deny**,
  as the Sessions tab does (Allow arms after a moment, and nothing is approved without you). When
  the account has reached its plan limit, each of its sessions has a **Hand over** button that
  names the account it goes to.
- The round floating button uses the same badges as the mini tray: an amber number for the steps
  waiting for your approval in all accounts (it was violet), and the clock in place of the red
  dot when the account it shows has reached its plan limit.
- An account at its plan limit now says which limit it hit and counts down to when it is back:
  "45m", "2h" or "6d" on its avatar, and "5-hour limit · back in 2h 10m (4:10 pm)" in the panel
  and its card. The time is the one Claude Code records with the limit, exact to the second. When
  the limit resets, the avatar shows a green tick and the account reads "Ready again" for 30
  minutes or until you open it.

## [1.1.0-preview.4] - 2026-10-30

The fourth macOS preview, a GitHub pre-release built from the `macos` branch, with a Windows
installer of the same code.

### Added

- The Sessions tab lists Cowork sessions next to Code sessions. Each row is marked **Code** or
  **Cowork**, and **All · Code · Cowork** above the search box filters the list.
- Cowork sessions can be moved, copied and deleted like Code sessions: the conversation, outputs
  and uploads go to a new session in the other account, without the settings that belong to the
  source account. The copy shows after the target's Claude is restarted; a move out of an account
  whose Claude is open leaves the original there.

## [1.1.0-preview.3] - 2026-10-29

The third macOS preview, a GitHub pre-release built from the `macos` branch, with a Windows
installer of the same code.

### Added

- A click on an account whose Claude window is in front (in the panel, on the floating button or
  in the tray or menu bar menu) minimises that window, as a click on a taskbar button does; the
  next click brings it back. On macOS this needs **Bring minimised Claude windows to the front**
  (Accessibility): macOS does not let Sessionmux hide another app, so without it the click brings
  the window forward as before.
- The Accounts tab shows the shortcut that shows or hides the panel under its buttons, while that
  shortcut is registered.

## [1.1.0-preview.2] - 2026-10-28

The second macOS preview, again a GitHub pre-release built from the `macos` branch, with a Windows
installer of the same code.

### Changed

- **macOS (preview):** the disk image now opens on a window that shows Sessionmux next to the
  Applications folder with an arrow between them, so installing is one drag.

## [1.1.0-preview.1] - 2026-10-28

A preview of Sessionmux for macOS, published as a GitHub pre-release built from the `macos` branch.
The stable Windows release stays 1.0.0; this pre-release carries a Windows installer of the same
code as well.

### Added

- **macOS (preview):** `Sessionmux.app` for macOS 13 or later, one universal app for Apple silicon
  and Intel, shipped as `Sessionmux-macOS.dmg` and `Sessionmux-macOS.zip` (also with the version in
  the name). Signed ad hoc and not notarized: macOS asks you to confirm it once with
  **Open Anyway**. Built and tested automatically on GitHub's macOS machines, not yet verified on a
  real Mac; the README lists what still needs checking.
- The full feature set on macOS: floating button and mini tray, a menu bar icon instead of the
  tray icon (no Dock icon), the **⌃⇧Space** hotkey, the panel with **⌘1/2/3** tabs and **⌥↑ / ⌥↓**
  reordering, accounts in `~/Library/Application Support/Claude-<name>`, session move, copy and
  hand-over, plan limits, approve from the panel, found profile folders, MCP sharing, **Open at
  login** and **Show in Finder**.
- Sign-in routing on macOS: Sessionmux takes the `claude://` handler through Launch Services while
  an extra account signs in and passes the link to that account's Claude with an Apple Event
  (macOS asks for Automation once). Off by default on macOS 26.4 and later, where every handler
  change asks "Use / Keep"; e-mail code sign-in is recommended there.
- macOS settings: **Bring minimised Claude windows to the front** (opt-in, uses Accessibility),
  **Remove Sessionmux's changes** (hooks, link handler and login item, since a Mac has no
  uninstaller) and **Give sign-in links back to Claude** after a declined restore.
- Release assets for macOS with SHA-256 lines in `SHA256SUMS`, `BUILDINFO-macOS.txt` and the same
  GitHub build-provenance attestation as the Windows installer.

### Changed

- The platform-specific code moved behind a platform layer shared by the Windows and macOS builds.
  Windows behaviour, file formats and settings are unchanged.
- The panel is hosted with wry 0.57.
- The hook helpers talk to the app over a per-user Unix socket on macOS (the named pipe stays on
  Windows); the message format is the same, with one added `show` request that a second start on
  macOS sends to bring up the running app's panel.

## [1.0.0] - 2026-10-26

First public release: a multi-account switcher for Claude Desktop on Windows.

### Added

- Run two or more Claude accounts side by side: the Main install plus extra accounts, each with
  its own Claude data folder (`%APPDATA%\Claude-<name>`), sign-in, colour and optional label.
- Switch Claude accounts without logging out: one-click open or focus of any account, **Open all**,
  and closing an account's window.
- Floating button in two shapes (the active account's icon, or a mini tray with the first three
  accounts) that snaps to the screen edge, a tray icon with an account menu, and the
  **Ctrl+Shift+Space** hotkey.
- Move Claude Code sessions between accounts: **Move to** and **Copy to** on the Sessions tab, with
  transcript, scratch folder and project memory, and rollback on failure.
- Copy and move of a session while its tab is open in Claude: Sessionmux copies the session as it
  is at that moment, and the original of a moved open session stays open in its account until you
  close it there.
- **Hand over** a session to another account that is signed in and not limited, which opens
  that account's Claude window when it is closed; optionally automatic when an account hits its
  plan limit, recognised from Claude Code's own local messages, with no network access. An
  automatic hand-over never closes or restarts a Claude window; from the panel, an open window is
  restarted only when you allow it and no session is running there.
- Approve from the panel (optional, off by default): waiting permission requests of every account
  appear on the Sessions tab with **Allow** and **Deny**, through hook entries that Sessionmux adds
  to `%USERPROFILE%\.claude\settings.json` after showing them, backs up first and removes when the
  option is turned off or the app is uninstalled. Nothing is approved automatically; without an
  answer, Claude's own prompt decides.
- Google and Apple sign-in for a second Claude account: while an extra account signs in,
  `claude://` links go to that account's window and Claude's own handler is restored afterwards.
- Discovery of existing `Claude-*` profile folders, same sign-in detection, optional sharing of
  Main's MCP server configuration, Start with Windows, and System, Light and Dark themes.
- A 1.7 MB native Windows app: one process of about 4 MB while idle; the WebView2 panel exists only
  while it is open.
- Per-user one-click installer with a WebView2 check; the uninstaller restores the `claude://`
  handler and removes Sessionmux's hook entries.
- About card with the version, build date, links, the attribution required by the license and the
  non-affiliation notice.

[Unreleased]: https://github.com/joyal-droid/sessionmux/compare/v1.0.0...HEAD
[1.1.0-preview.4]: https://github.com/joyal-droid/sessionmux/releases/tag/v1.1.0-preview.4
[1.1.0-preview.3]: https://github.com/joyal-droid/sessionmux/releases/tag/v1.1.0-preview.3
[1.1.0-preview.2]: https://github.com/joyal-droid/sessionmux/releases/tag/v1.1.0-preview.2
[1.1.0-preview.1]: https://github.com/joyal-droid/sessionmux/releases/tag/v1.1.0-preview.1
[1.0.0]: https://github.com/joyal-droid/sessionmux/releases/tag/v1.0.0
