# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Keep this file and `changelog.yaml` in sync by hand.** nfpm builds the package's
> `changelog.Debian.gz` from `changelog.yaml`, which uses the
> [goreleaser/chglog](https://github.com/goreleaser/chglog) schema and cannot read Markdown.
> Nothing enforces the correspondence, so an entry added here needs the same entry there.

## [Unreleased]

## [0.7.6] - 2026-12-11

### Fixed

- Update module golang.org/x/sys to v0.51.0 (#94)

## [0.7.5] - 2026-12-09

### Maintenance

- Update go toolchain directive to v1.27.5

## [0.7.4] - 2026-11-13

### Fixed

- Require libadwaita 1.2 for the settings app

## [0.7.3] - 2026-11-12

### Maintenance

- Update go toolchain directive to v1.27.4 (#77)

## [0.7.2] - 2026-11-10

### Fixed

- Update module golang.org/x/sys to v0.50.0 (#76)

## [0.7.1] - 2026-10-21

### Maintenance

- Update go toolchain directive to v1.27.3 (#64)
- Update module github.com/golangci/golangci-lint/v2 to v2.15.0 (#63)
- Pin node.js to 0e5f906

## [0.7.0] - 2026-10-18

### Added

- **A settings app.** The new `retrosaver-gtk` package adds Retrosaver to the GNOME app
  grid: a GTK 4 window to turn the screensaver on and off, set the timings and the monitor
  mode, and tick the modules it may show, each listed with its description. Changes save
  as you make them, and the daemon reloads them by itself. It is a separate,
  architecture-independent package, so the daemon still needs no Python or GTK. Install it
  with `sudo apt install retrosaver-gtk`. Nothing in it is Debian-specific, and
  `docs/development.md` has notes for packaging it elsewhere, such as the Fedora COPR.
  A play button on each module previews it in a window before you pick it, and holds
  the screensaver off meanwhile.
- **`retrosaver preview [--geometry WxH] <module>`** shows any installed module in an
  ordinary window, without touching a running daemon.
- **`retrosaver config show [--json]` and `retrosaver config set KEY=value...`** print and
  change the settings from the command line. `set` keeps the file's comments and layout,
  validates everything before writing, and replaces the file in one rename, so a mistake
  leaves it untouched.
- **`retrosaver list --all --json`** lists every installed module with its name,
  description and whether the current settings select it.

## [0.6.2] - 2026-10-17

### Fixed

- Update module github.com/godbus/dbus/v5 to v5.2.4 (#60)
- Age-gate the runner image through GitHub releases

### Maintenance

- Update dependency goreleaser/nfpm to v2.48.0

## [0.6.1] - 2026-10-14

### Fixed

- Update module github.com/godbus/dbus/v5 to v5.2.3

### Maintenance

- Update module golang.org/x/vuln to v1.9.0 (#54)

## [0.6.0] - 2026-10-11

### Added

- Signed apt repository on GitHub Pages (`stable main`, amd64 and arm64), rebuilt from every
  release, so `apt upgrade` picks up new versions. See the README's install section for the
  key and source line. Opening the repository in a browser shows a page with the same
  instructions and the versions it serves.
- The package installs the repository's signing key to
  `/usr/share/keyrings/retrosaver-archive-keyring.asc` and keeps it up to date, so a
  renewed key arrives with `apt upgrade` instead of expiring on you.

## [0.5.1] - 2026-10-11

### Fixed

- Update module golang.org/x/sys to v0.49.0 (#45)

### Maintenance

- Update go toolchain directive to v1.27.2 [security]

## [0.5.0] - 2026-10-01

### Added

- `MONITORS=different` puts a different module on each monitor. Every switch changes all
  of them at once, and a module that quits is replaced on its own monitor while the
  others keep running. The default, `MONITORS=same`, keeps one module on every monitor
  as before. `retrosaver run` takes several module names too, one per monitor. Thanks
  to @christofdamian for the idea.

## [0.4.0] - 2026-10-01

### Fixed

- A module that quits or crashes while it is on screen no longer leaves the monitors
  black until the session locks. The daemon closes its windows and starts a different
  module, up to three times per idle period; after that it leaves the desktop showing
  until the lock stage or until you come back. `retrosaver stop` from another shell looks
  the same to the daemon, so while the daemon is running it gets a replacement module too.
- A lock that arrives with no keyboard or mouse activity, such as `loginctl lock-session`
  over SSH, now stops the screensaver. Before, the module kept running unseen behind GNOME's
  lock screen until the lock stage, using the GPU the whole time.

## [0.3.0] - 2026-10-01

### Added

- On a multi-monitor desktop every monitor now gets the screensaver, not just one. Each
  monitor runs its own copy of the module, sized to that monitor, so mixed sizes and
  fractional scaling both work. `retrosaver run` prints one PID per monitor, and the
  runtime PID file holds one per line. Thanks to @christofdamian.

### Changed

- `retrosaver run` now stays in the foreground while the module runs. Ctrl-C,
  `retrosaver stop` from another shell, or the module exiting ends it.
- `wmctrl` and `xdotool` are no longer dependencies. retrosaver creates the saver windows
  itself.
- `retrosaver setup` and `teardown` no longer tell you to run `apt`. Their hints now name
  the packages and leave the package manager to you, so they read correctly on Fedora.
  Thanks to @christofdamian.

### Fixed

- Modules that size themselves only once, such as `anemone`, drew into a 1280×720 corner
  and left the rest of the screen black. Every module now starts in a window that is
  already fullscreen.

### Documentation

- The README points Fedora users at the community-maintained
  [COPR package](https://copr.fedorainfracloud.org/coprs/cdamian/retrosaver/).

## [0.2.4] - 2026-09-30

### Fixed

- `retrosaver stop` no longer hands `idle-delay` back to GNOME while the daemon is still
  running. Stopping a module started by hand with `retrosaver run` used to restore the
  saved value, so gnome-shell's own blanking came back underneath a daemon that still
  believed it owned the idle policy, until its next reset. `stop` now leaves `idle-delay`
  alone when a daemon is running; with no daemon, including the unit's own
  `ExecStopPost`, it restores as before.

### Maintenance

- Stop publishing the author's private development container configuration to the GitHub
  mirror. Nothing that builds, tests or packages retrosaver used it.

## [0.2.3] - 2026-09-14

### Fixed

- Keep track of the running module after the screensaver switches to another one. Each
  switch deleted the new module's runtime state files, so from then until the next idle
  period `retrosaver stop` run from a shell stopped the module but left `unclutter-xfixes`
  running, hiding the pointer across the whole desktop, and `retrosaver run` could not see
  the running module and would start a second one over it. The daemon's own teardown was
  unaffected. A module now removes the state files only while they still name it.

### Added

- `scripts/demo.sh` previews display modules one after another in an ordinary window,
  printing each module's name and description before it starts. It holds a GNOME idle
  inhibitor while it runs, so the daemon cannot start a fullscreen module over the demo or
  lock the session.

### Maintenance

- Update module golang.org/x/vuln to v1.8.0

## [0.2.2] - 2026-09-08

### Fixed

- Update module golang.org/x/sys to v0.48.0. It declares `go 1.26.0`, so building from
  source now needs Go 1.26 or newer. With the default `GOTOOLCHAIN=auto` such a Go fetches
  and builds with the toolchain `go.mod` names (go1.27.1).

## [0.2.1] - 2026-09-08

### Fixed

- Do not start the screensaver when the session is already locked. Locking with Super+L is
  keyboard input, so it resets the idle clock rather than stopping it, and the saver stage
  came due `SAVER_DELAY` later against a locked session — launching a module behind GNOME's
  lock shield, where it was invisible but still drove the GPU and woke the display. The
  saver stage now reads logind's `LockedHint` and skips the launch; the lock and blank
  stages still run on schedule, so the display still powers off. The check fails open, so a
  lock state that cannot be read starts the screensaver as before. This suppresses
  *starting* a module on a locked session; a module already on screen when a lock arrives
  without any user activity — `loginctl lock-session` over SSH, a lid close — still runs
  until the lock or blank stage stops it.

## [0.2.0] - 2026-09-08

### Added

- Cycle through the allowed modules during a long idle period. The saver now swaps to
  another module every `CYCLE_AFTER` seconds (default 300), picked at random from those
  not yet shown this idle period, so a long break is a slideshow rather than a quarter of
  an hour of the same fractal. Set `CYCLE_AFTER=0` for the previous behaviour. Once every
  selectable module has been shown the set starts over, and if only one module is
  selectable nothing switches.

### Fixed

- A daemon that started on a session that had already been idle past several switch
  intervals no longer walks the whole missed series back-to-back, launching one module
  after another as fast as they could start. Intervals already idled through are skipped.

### Maintenance

- Update module golang.org/x/sys to v0.47.0

## [0.1.1] - 2026-09-02

### Fixed

- Update module golang.org/x/sys to v0.44.0 [security]. It declares `go 1.25.0`, so
  building from source now needs Go 1.25 or newer.
- Map the bot identities in the mirror's mailmap
- Stop the ref normalisation failing when there is nothing to drop

### Maintenance

- Update module golang.org/x/vuln to v1.7.0
- Update go toolchain directive to v1.27.1
- Update dependency dominikh/go-tools to v2026
- Point user-facing metadata at the public GitHub project
- Prune AI tooling to what this project uses

## [0.1.0] - 2026-09-02

### Added

- Publish .debs to an upstream apt repository. Public releases ship the `.deb` files as
  release assets instead.

### Fixed

- Return Defaults from the config-path failure too
- Close silent-failure and process-lifecycle paths

### Maintenance

- Align conventions, close test gaps, and widen the CI gates

## [0.0.4] - 2026-09-01

### Fixed

- Releasing no longer races with itself. `version-release.yaml` both pushed the tag *and*
  dispatched `release.yaml`, and on Forgejo 16 the tag push fires `release.yaml` on its
  own — so two runs competed for one release and the loser died with `KeyError: 'id'`
  trying to create a release that already existed. The tag push is now the only trigger.
- Creating a release is idempotent and fails loudly. It reuses an existing release for the
  tag, skips assets already attached, uses `--fail-with-body` on every call, and asserts
  four assets before finishing. Previously the upload `curl` had no `--fail`, so a 401
  printed its status code and the job still went green with an assetless release.

## [0.0.3] - 2026-09-01

### Fixed

- Upgrading the package now restarts the daemon. `apt install` replaces
  `/usr/bin/retrosaver` on disk but does not restart a `systemd --user` service, so the old
  process kept running — `/proc/<pid>/exe` reading `"(deleted)"` — and a newly installed
  feature was on disk but not actually running. A new `postinst` runs
  `deb-systemd-invoke --user daemon-reload` and `--user restart retrosaver.service`, which
  also makes a changed unit file visible to systemd. Users who never ran `retrosaver setup`
  are skipped, so this cannot start the daemon for someone who did not opt in.

## [0.0.2] - 2026-09-01

### Added

- The daemon re-reads its configuration without a restart. It watches
  `~/.config/retrosaver/retrosaver.conf` with inotify, so saving the file is enough, and it
  also reloads on `SIGHUP` — exposed as `systemctl --user reload retrosaver`. Reloading
  keeps the process, its D-Bus connection and its ownership of `idle-delay`, all of which a
  restart drops for a moment.

### Notes

- A reload behaves like user activity: any module on screen is torn down and the stages
  re-arm from zero, counted from the moment the file was saved.
- A configuration that fails to parse is not applied. The error is logged and the previous
  settings stay in force, because exiting would leave the session with no screensaver and
  no auto-lock.

## [0.0.1] - 2026-09-01

First release.

### Added

- Idle daemon for GNOME on Wayland, driven by `org.gnome.Mutter.IdleMonitor` — the only
  idle signal GNOME exposes, since its compositor implements no Wayland idle protocol.
- Three stages, all timed from when the session goes idle, and all torn down and re-armed
  by any user activity: a random XScreenSaver display module fullscreen at 5 minutes,
  GNOME's own lock screen at 20 minutes, display off at 22 minutes.
- Six subcommands in one static binary: `daemon`, `run`, `stop`, `list`, `setup`,
  `teardown`.
- Per-user installation through `retrosaver setup` / `teardown` rather than Debian
  maintainer scripts, since enabling a `systemd --user` unit and setting `idle-delay`
  need the user's own session bus.
- Module discovery by intersecting `/usr/share/xscreensaver/config/*.xml` basenames with
  the executables in `/usr/libexec/xscreensaver/`, so the list follows installed packages
  instead of a hardcoded inventory.
- `.deb` packages for amd64 and arm64, declaring `Conflicts: xscreensaver` — the
  xscreensaver daemon is the broken component and would autostart and emit errors.
- Manual page, README and `changelog.Debian.gz` shipped in the package.

### Known limitations

- **This is not a screen locker** and cannot be one: a module is an ordinary X11 window
  and X11 grabs do not work under XWayland. Security comes from the lock stage handing off
  to GNOME.
- `setup` sets `idle-delay` to `0`, so the daemon owns the whole idle policy. If it is not
  running there is no auto-lock; `Restart=always`, `ExecStopPost` and `teardown` all exist
  to bound that.
- GNOME on Wayland only. KDE and wlroots support the Wayland idle protocols, so upstream
  xscreensaver 6.11+ works there natively.

[Unreleased]: https://github.com/c-premus/retrosaver/compare/v0.7.6...HEAD
[0.7.6]: https://github.com/c-premus/retrosaver/compare/v0.7.5...v0.7.6
[0.7.5]: https://github.com/c-premus/retrosaver/compare/v0.7.4...v0.7.5
[0.7.4]: https://github.com/c-premus/retrosaver/compare/v0.7.3...v0.7.4
[0.7.3]: https://github.com/c-premus/retrosaver/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/c-premus/retrosaver/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/c-premus/retrosaver/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/c-premus/retrosaver/compare/v0.6.2...v0.7.0
[0.6.2]: https://github.com/c-premus/retrosaver/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/c-premus/retrosaver/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/c-premus/retrosaver/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/c-premus/retrosaver/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/c-premus/retrosaver/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/c-premus/retrosaver/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/c-premus/retrosaver/compare/v0.2.4...v0.3.0
[0.2.4]: https://github.com/c-premus/retrosaver/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/c-premus/retrosaver/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/c-premus/retrosaver/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/c-premus/retrosaver/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/c-premus/retrosaver/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/c-premus/retrosaver/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/c-premus/retrosaver/compare/v0.0.4...v0.1.0
[0.0.4]: https://github.com/c-premus/retrosaver/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/c-premus/retrosaver/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/c-premus/retrosaver/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/c-premus/retrosaver/releases/tag/v0.0.1
