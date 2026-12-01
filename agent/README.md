# Agent control (TerminalGravity fork)

This fork lets an agent use or check a specific Ghostty tab by its tab ID,
on macOS and on Linux (Omarchy).

## Get a tab ID

- Right-click the tab and click **Copy Tab ID**. The ID looks like
  `tab-72473fe00` (macOS) or `tab-5609566314d0` (Linux).
- On macOS, `gtab id` prints the ID of the tab it runs in.
- `gtab list` prints every tab: ID, `*` for the selected tab, title,
  working directory.

An ID stays the same while the tab is open. A tab gets a new ID when
Ghostty restarts.

## Use a tab

```sh
gtab read  tab-72473fe00            # text visible now
gtab read  tab-72473fe00 --all -n 40  # last 40 lines, including scrollback
gtab send  tab-72473fe00 'npm test' --enter
gtab key   tab-72473fe00 ctrl-c
gtab focus tab-72473fe00
```

`send` pastes the text. `key` accepts: enter, tab, escape, up, down, left,
right, backspace, ctrl-c, ctrl-d, ctrl-l.

## How it works

- macOS: Ghostty's AppleScript dictionary. The fork adds the read-only
  terminal properties `screen contents` and `visible contents`.
- Linux: each Ghostty process registers `com.mitchellh.ghostty.Control1`
  at `/com/mitchellh/ghostty/Control` on the session bus and owns
  `com.mitchellh.ghostty.Control.p<pid>`. Methods: `ListTabs`,
  `ReadText(id, scrollback)`, `SendText(id, text, raw)`, `Focus(id)`.
  Raw text uses Zig string escapes (`\r`, `\x03`).

Any process of the same user can call these interfaces. That is the same
trust level as AppleScript on macOS.

## Branches and releases

- `main` is upstream `main` plus the fork commits. Start new fork work on a
  branch from `main`, then merge it into `main`.
- A release is a tag `vX.Y.Z-tg.N`: the upstream release `vX.Y.Z` plus the
  fork commits. The first release is `v1.4.0-tg.1`.
- Build a release with `-Dversion-string=X.Y.Z+tg.N`. Without it, the build
  stops at a tag that is not `vX.Y.Z`. Do not use `X.Y.Z-tg.N`, because a
  pre-release version puts the app on the tip channel.

The commands use `upstream` for ghostty-org/ghostty and `origin` for
TerminalGravity/ghostty.

## Make a release

1. `git fetch upstream --tags`, then `git switch -c release/vX.Y.Z vX.Y.Z`.
2. Cherry-pick the fork commits of the last release, for example
   `git cherry-pick v1.4.0..v1.4.0-tg.1`. Also cherry-pick fork commits that
   `main` got after that release.
3. Set `_ghosttyver`, `_tgrel`, `_zigver` and the Zig checksums in
   `dist/omarchy/PKGBUILD`. Use the Zig version in `build.zig.zon`
   (`minimum_zig_version`). Commit, and copy the commit to `main`.
4. `git tag -a vX.Y.Z-tg.N`, then `git push origin vX.Y.Z-tg.N main`.
5. `gh release create vX.Y.Z-tg.N --verify-tag` with notes. The builds are
   not signed, so attach no binaries.
6. macOS (needs Xcode):
   `zig build -Doptimize=ReleaseFast -Dversion-string=X.Y.Z+tg.N`. Keep the
   default prefix, because the Xcode project copies its resources from
   `zig-out/share`. Then `rm -rf zig-out-release && ditto zig-out zig-out-release`,
   and run `agent/install-macos.sh` as its header shows. Quitting Ghostty
   closes every tab.
7. Omarchy: `ghostty-tg-update` (a link to `dist/omarchy/ghostty-tg-update`).
   It builds the newest release tag and installs it with `sudo pacman -U`.
   Open windows keep running.
