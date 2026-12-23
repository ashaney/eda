<p align="center">
  <img src="assets/banner.jpg" alt="eda (枝) — Miller-columns terminal file manager written in Blood" width="100%">
</p>

<p align="center">
  <img src="assets/icon.jpg" alt="eda icon" width="56" valign="middle">&nbsp;&nbsp;
  <strong>eda (枝)</strong> — A fast Miller-columns terminal file manager written in <a href="https://github.com/anomalyco/blood">Blood</a>.
</p>

---

`eda` (Japanese *branch*) is a 3-pane terminal file manager inspired by `ranger`, `yazi`, and `nnn`, built on Blood's first-party `terminal`, `git`, `md`, `syntax`, `fuzzy`, `image`, and `walk` packages with zero external C libraries.

> **Pre-alpha note:** Tested on **Blood 0.0.19** (Linux x86-64). Blood is early pre-alpha and changes quickly before 1.0.

## Features

- **Framed 3-pane Miller layout** in a sumi-ink and vermilion palette that follows your terminal's light or dark background (24-bit truecolor with automatic 256-color fallback), breadcrumb header, relative mtimes, and human-readable sizes.
- **Fast in huge folders and repos:** git status and previews load on background threads, folders already on screen open without being read again, and only visible rows are looked up on disk.
- **Background copies:** pasting or trashing across disks runs while you keep browsing, with progress in the status bar. `Esc` stops it and removes the unfinished item; `q` quits once it is done.
- **No hidden file names:** names that are not valid UTF-8 are shown with their bytes spelled out (`caf\xE9.txt`) and can be opened, copied, renamed, and trashed. Only the fuzzy jump leaves them out. `file2` sorts before `file10`.
- **Live updates:** files created, changed, or deleted by other programs show up on their own, with the cursor and scroll kept in place (inotify on Linux, a once-a-second check elsewhere).
- **Git awareness (`pkg/git`):** displays the active branch and dirty count in the top bar, `M`/`A`/`?`/`D`/`!` badges next to changed files, and `·` on dirty folders.
- **Rich previews:**
  - Rendered GFM Markdown (`pkg/md`) with styled headings, lists, quotes, tables, and emphasis.
  - Stateful syntax highlighting with line numbers (`pkg/syntax`) for `.blood`, `.rs`, `.py`, `.sh`, `.json`, `.js`/`.ts`, `.c`/`.h`, `.sql`, and `.diff`.
  - Bounded prefix reads (first 48 KiB / 260 lines) so large files and binaries preview cleanly without exhausting RAM or blocking on special files.
  - Pictures drawn in the terminal's own cells (`pkg/image`): PNG, JPEG, GIF, WebP, BMP, QOI, and PPM, turned upright by their EXIF data. No graphics protocol needed; Ghostty, kitty, and WezTerm get the finest detail.
  - Child directory listings when a folder is selected.
- **Subtree fuzzy jump (`f` or `Ctrl-p`):** walks the subtree respecting `.gitignore` (`pkg/walk` + `pkg/fuzzy`), previews each match with the matched letters lit up, and jumps to the chosen file's directory with it selected.
- **Most used folders (`z`):** lists the folders you spend time in, best first, and narrows as you type. A folder counts once you have stayed for two seconds. Kept in `eda/visits` under `$XDG_STATE_HOME` or `~/.local/state`.
- **Undo (`u`):** puts back the last trash, move, or rename, one after another, for as long as Eda is open. It never overwrites a file that has taken the place.
- **Tabs, filters, bookmarks, and quick jumps:** up to 9 tabs (`t`, `x`, `[`/`]`, `1`–`9`), live directory fuzzy filter (`/`), quick-jump chord menu (`g`), and persistent single-key bookmarks (`m<a-z>` / `'<a-z>`).
- **Clean shell and editor integration:** suspends the TUI for `$EDITOR` (`e`/`Enter`), `$SHELL` (`S`), and `Ctrl-z`; writes raw directory bytes to `--cwd-file`; supports `--pick`, `--choose-file`, and `--print0`.
- **Safe file mutations:**
  - Atomic exclusive create (`a`, end with `/` for directories, traversal rejected).
  - Bulk rename: mark items and press `R` to edit all their names in `$EDITOR`. Items may trade names, and nothing changes if any new name would clash.
  - Non-overwriting rename (`R`), streaming permission-preserving copy (`yy` + `p`), and move (`dd` + `p`) with self/descendant, symlink-alias, and mount-boundary guards. Moving an item into the folder it is already in leaves it alone; copying it there makes a duplicate such as `notes.txt.1`.
  - FreeDesktop Trash (`D`) writing both `Trash/files/<name>` and `Trash/info/<name>.trashinfo` under `$XDG_DATA_HOME/Trash` or `$HOME/.local/share/Trash`.
  - `--read-only` disables all file mutations, undo, bookmark and `z` history writes, `$EDITOR`, `$SHELL`, and `o` (while leaving navigation and OSC 52 clipboard yank available).

## Build and install

Requires [Blood 0.0.19](https://github.com/anomalyco/blood) and Clang 16+ on Linux or macOS.

```sh
git clone https://github.com/ashaney/eda.git
cd eda
blood test && blood check
blood build eda.main --opt z --lto full -o eda
install -m 755 eda ~/.local/bin/eda
```

`--opt z --lto full` makes the binary about a quarter smaller. Some keys take up to 0.3 ms longer; leave both flags out for the fastest build.

## Usage

```sh
eda                                # browse the current directory
eda /path/to/dir                   # start in a specific directory
eda --hidden                       # show dotfiles on startup
eda --read-only                    # disable all write actions, editor, and shell
eda --pick                         # print chosen file(s) to stdout on Enter
eda --pick --print0                # NUL-delimited picker output
eda --choose-file /tmp/picked      # write chosen file(s) to a file
eda --cwd-file /tmp/eda.cwd        # write final directory on clean quit
```

### Shell `cd`-on-quit wrapper

Generate a shell function `e` that changes your shell's working directory to wherever you quit `eda`:

**Bash** (`~/.bashrc`):
```sh
eval "$(eda --init bash)"
```

**Zsh** (`~/.zshrc`):
```zsh
eval "$(eda --init zsh)"
```

**Fish** (`~/.config/fish/config.fish`):
```fish
eda --init fish | source
```

## Keybindings

| Key | Action |
|---|---|
| `j` / `k`, `Down` / `Up` | Move selection |
| `h` / `l`, `Left` / `Right` | Parent directory / enter directory |
| `Enter` | Enter directory, pick file (`--pick`), or open file in `$EDITOR` |
| `G`, `Home` / `End`, `Ctrl-d` / `Ctrl-u` | Jump to bottom/top, half-page down/up |
| `J` / `K`, wheel over it | Scroll preview pane (clamped to viewport) |
| `f` / `Ctrl-p` | Recursive fuzzy jump across subtree |
| `/` | Live fuzzy filter in current directory (`Enter` keep, `Esc` clear) |
| `g` | Quick-jump menu (`g` top, `h` `~`, `c` config, `d` `~/Downloads`, `t` `/tmp`, `/` root) |
| `z` | Jump to one of your most used folders |
| `m<a-z>` / `'<a-z>` | Save / jump to persistent bookmark |
| `t` / `x` / `[` `]` / `1`–`9` | New / close / switch tabs |
| `.` / `s` / `r` | Toggle dotfiles / cycle sort (`name`, `size`, `mtime`) / reload |
| `Space` / `v` | Toggle mark / clear marks |
| `e` / `S` / `Ctrl-z` | Open in `$EDITOR` / drop to `$SHELL` / suspend |
| `o` | Open in the desktop's default app (`$OPENER`, else `xdg-open` or `open`) |
| `yy` / `dd` / `p` | Yank for copy / cut for move / confirm paste |
| `yp` / `yn` | Copy path / filename to clipboard (OSC 52 with mux passthrough) |
| `a` / `R` / `D` | Create (`dir/` for folder) / rename, or edit all marked names / confirm FreeDesktop Trash |
| `u` | Undo the last trash, move, or rename |
| `~` / `-` | Jump to home / previous directory |
| `?` | Toggle in-app keybinding help |
| `q` | Quit, once any running copy is done |
| `Esc` | Stop a running copy, clear the filter, or quit |

## License

[MIT](LICENSE)
