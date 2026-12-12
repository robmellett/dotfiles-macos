## Backup Existing Configs

```shell
# Update the .zshrc
cp ~/.zshrc ./zsh

# Update Aerospace
cp -R ~/.config/aerospace/ ./aerospace

# Update Ghostty
cp -R ~/.config/ghostty/config ./ghostty

# Update Claude
cp -R ~/.claude/settings.json ./claude
```

## Aerospace Notes

## Migrate AeroSpace config to config-version 2, switch bindings to ctrl

### 1. Config-version 1 → 2 migration

Silences the startup warning `The current 'config-version = 1' is outdated`.

- Added `config-version = 2`
- Added explicit `persistent-workspaces = ["1" … "10"]`

The second line is the important one. v2's only breaking change is that
`persistent-workspaces` no longer infers its value from the right-hand side of
keybindings — it now defaults to `[]`. Bumping the version alone would have
silenced the warning while quietly making workspaces 1–10 disappear whenever
empty, leaving `workspace-to-monitor-force-assignment` with nothing to assign.

Captured the v1 inferred value before migrating (`aerospace list-workspaces
--monitor all` → `1 2 3 4 5 6 7 8 9 10`) and set the list to match, so
behaviour is unchanged.

### 2. Keybindings: alt → ctrl

Rebound all 47 bindings across `[mode.main.binding]` and
`[mode.service.binding]`, plus the commented-out `alt-enter` example.

Two `alt` references were left in place intentionally — they are documentation,
not bindings:
- the comment describing the macOS `cmd-alt-h` shortcut
- the `# All possible modifiers: cmd, alt, ctrl, shift` reference line

Note AeroSpace's modifier token is `ctrl`, not `control`.

### 3. Disabled 13 conflicting macOS shortcuts (not visible in this diff)

macOS system shortcuts take precedence over app-registered global hotkeys, so
`ctrl-1`–`ctrl-5` and every `ctrl`+arrow binding were being swallowed before
AeroSpace saw them. Disabled via `com.apple.symbolichotkeys`:

| IDs | macOS shortcut | Frees |
|---|---|---|
| 118–122 | Switch to Desktop 1–5 | `ctrl-1` … `ctrl-5` |
| 79–82 | Move left/right a space | `ctrl-left/right`, `ctrl-shift-left/right` |
| 32–35 | Mission Control / App Windows | `ctrl-up/down`, `ctrl-shift-up/down` |

Ctrl+F1–F8 (keyboard access) and Ctrl+Shift+Cmd+3/4 (screenshots) were left
enabled — they don't overlap with any binding.

**Backup:** `~/.config/aerospace/symbolichotkeys-backup.plist`

```
defaults import com.apple.symbolichotkeys ~/.config/aerospace/symbolichotkeys-backup.plist
/System/Library/PrivateFrameworks/SystemAdministration.framework/Resources/activateSettings -u
```

### Verification

- `aerospace reload-config --dry-run --warnings-as-errors` → exit 0, no output
- `aerospace reload-config` → exit 0, applied live
- `aerospace list-workspaces --monitor all` → `1 2 3 4 5 6 7 8 9 10`, unchanged
- `aerospace config --get mode.main.binding --keys` → all 47 bindings on `ctrl-`

### Known remaining conflicts

These are app-level, not system-level, so AeroSpace's global grab wins and takes
the keys *from* the app. Not addressed here:

- `ctrl-j` / `ctrl-l` / `ctrl-f` / `ctrl-t` — shadow readline newline /
  clear-screen / forward-char / fzf file search in Ghostty and Warp
- `ctrl-tab` / `ctrl-shift-tab` — shadow tab cycling in Brave and Chrome

Fix if they become annoying: move those specific bindings to `ctrl-shift`.

## Keybindings match Omarchy

The `[mode.main.binding]` section mirrors the Omarchy (Hyprland) defaults from
[robmellett/dotfiles](https://github.com/robmellett/dotfiles), translating
modifiers as `SUPER → ctrl`, `CTRL → cmd`, `ALT → alt`, `SHIFT → shift`.

| Action | Omarchy | AeroSpace |
|---|---|---|
| Terminal (Ghostty) | `SUPER + RETURN` | `ctrl-enter` |
| Browser (Brave) | `SUPER + SHIFT + RETURN` | `ctrl-shift-enter` |
| Full screen | `SUPER + F` | `ctrl-f` |
| Toggle floating/tiling | `SUPER + T` | `ctrl-t` |
| Toggle split | `SUPER + J` | `ctrl-j` |
| Cycle layout (tiles/accordion) | `SUPER + L` | `ctrl-l` |
| Focus window | `SUPER + arrows` | `ctrl-arrows` |
| Next/previous window | `ALT + TAB` / `ALT + SHIFT + TAB` | `alt-tab` / `alt-shift-tab` |
| Swap window | `SUPER + SHIFT + arrows` | `ctrl-shift-arrows` |
| Resize width / height | `SUPER + MINUS/EQUAL` / `+ SHIFT` | `ctrl-minus/equal` / `ctrl-shift-minus/equal` |
| Resize a little / a lot | add `ALT` / `CTRL` | add `alt` / `cmd` |
| Switch to workspace | `SUPER + 1-0` | `ctrl-1-0` |
| Move window to workspace | `SUPER + SHIFT + 1-0` | `ctrl-shift-1-0` |
| Move window silently | `SUPER + SHIFT + ALT + 1-0` | `ctrl-alt-shift-1-0` |
| Next/previous workspace | `SUPER + TAB` / `SUPER + SHIFT + TAB` | `ctrl-tab` / `ctrl-shift-tab` |
| Former workspace | `SUPER + CTRL + TAB` | `ctrl-cmd-tab` |
| Move window to monitor | `SUPER + SHIFT + CTRL + arrows` | `ctrl-cmd-shift-arrows` |
| Focus next/previous monitor | `CTRL + ALT + TAB` / `+ SHIFT` | `cmd-alt-tab` / `cmd-alt-shift-tab` |

Left to macOS: close (`cmd-w` / `cmd-q`), minimize (`cmd-m`), clipboard, and
screenshots. Not ported: move workspace to monitor (AeroSpace refuses for
force-assigned workspaces, which is all of 1–10), scratchpad, window groups and
the Omarchy menus.
```

Two things worth knowing before you open it:

**Section 3 won't appear in the diff.** The macOS hotkey change is a system preference, not a file in this repo — reviewers can't see it or reproduce it by checking out the branch. Anyone applying this config on another machine has to disable those shortcuts separately or `ctrl-1`–`ctrl-5` will silently do nothing for them. That's why I gave it its own section rather than a footnote.

**`/Users/rob/.config/aerospace` isn't a git repo**, so nothing is staged or committed. If your dotfiles repo symlinks to this directory, the backup plist I wrote there will show up as a new untracked file — you may want to gitignore it rather than commit a snapshot of your personal system settings.
