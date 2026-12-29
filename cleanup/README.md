# 🧹 Disk Cleanup Tool

Interactive scripts for safely cleaning up disk space by removing cache files, development artifacts, and temporary data. Three implementations share the same options and output format:

- `cleanup-disk` — macOS (Bash)
- `cleanup-disk-linux` — Arch/CachyOS + GNOME (Bash), see [Linux variant](#-linux-variant)
- `cleanup-disk.ps1` — Windows (PowerShell 7+)

![Bash](https://img.shields.io/badge/Bash-4.0%2B-green)
![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Linux%20%7C%20Windows-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## ✨ Features

- **Safe Cleanup**: Removes only regenerable caches and temporary files
- **Interactive Mode**: Prompts for confirmation before each cleanup category
- **Dry Run Support**: Preview what would be deleted without actually removing anything
- **Smart Detection**: Only shows cleanup options for installed tools
- **Detailed Statistics**: Reports success, skipped, and failed operations
- **Color-Coded Output**: Easy-to-read terminal output with status indicators

## 🎯 What It Cleans

| Category | Items Cleaned |
|----------|---------------|
| **Development** | Xcode DerivedData, iOS DeviceSupport, Simulators |
| **Creative** | Adobe Premiere/After Effects media cache |
| **Browsers** | Chrome, Firefox, Brave, Edge, Safari caches |
| **Package Managers** | npm, pnpm, yarn, pip, Homebrew, Composer |
| **Build Tools** | Maven, Gradle, Ivy, Cargo (Rust) |
| **System** | Log files (30+ days old), Saved Application States |
| **Trash** | System Trash, Google Drive, Dropbox, iCloud |
| **Other** | Spotify, Playwright, Thunderbird, TypeScript caches |

## 📦 Installation

```bash
# Clone or copy the script to your bin directory
cp cleanup-disk ~/bin/cleanup/

# Make it executable
chmod +x ~/bin/cleanup/cleanup-disk

# Add to PATH (add to ~/.zshrc or ~/.bashrc)
export PATH="$HOME/bin/cleanup:$PATH"
# Command aliases:
alias cleanup="cleanup-disk"
alias cleanup-dry="cleanup-disk --dry-run"
alias cleanup-all="cleanup-disk --all"
```

## Usage

```bash
cleanup-disk [OPTIONS]
```

### Options

| Option | Description |
|--------|-------------|
| `-d`, `--dry-run` | Show what would be deleted without deleting |
| `-a`, `--all` | Clean everything without prompts (non-interactive) |
| `-c`, `--common` | Auto-clean common items (browsers, package managers, logs) |
| `-h`, `--help` | Show help message |

### Examples

```bash
# Interactive mode (default) - prompts for each category
cleanup-disk

# Preview what would be cleaned (recommended first run)
cleanup-disk --dry-run

# Clean common caches without prompts
cleanup-disk --common

# Full automatic cleanup (use with caution)
cleanup-disk --all

# Combine dry-run with common to preview
cleanup-disk -d -c
```

## Output Example

```
════════════════════════════════════════
  macOS Disk Cleanup Tool
════════════════════════════════════════

Current disk usage:
Used: 180G / Free: 70G (72% full)

? Clean browser caches (Chrome, Firefox, Brave, Edge)? (y/N): y
> ✓ Removing: Google caches (incl. Chrome) (1.2G)
> ✓ Removing: Firefox Cache (340M)
> ⊘ Brave Cache - Not found, skipping

════════════════════════════════════════
Cleanup complete!

Final disk usage:
Used: 178G / Free: 72G (71% full)

Space freed: ~1.5GB

Summary:
> ✓ Successfully cleaned: 12 items
> ⊘ Skipped (empty): 3 items
> ⊘ Skipped (not found): 5 items
════════════════════════════════════════
```

## Technical Details

### Dependencies

- **Required**: Bash 4.0+, macOS (tested on Monterey, Ventura, Sonoma, Sequoia)
- **Optional**: Xcode, Node.js, Python, Homebrew, Rust, Java (for respective cleanups)

### Safety Features

- Checks if applications are running before cleaning their caches
- Uses `du` to calculate sizes before deletion
- Skips empty directories automatically
- Graceful error handling with detailed failure reports
- Uses Finder AppleScript for safe Trash emptying

### Environment Variables

The script automatically sets:
- `HOMEBREW_NO_AUTO_UPDATE=1` - Prevents Homebrew from auto-updating during cleanup

## Important Notes

1. **iOS Backups**: The script can clean iOS device backups. Only use this option if you have recent iCloud or iTunes backups.

2. **Safari Cleanup**: For complete Safari cache cleanup, close Safari before running.

3. **Xcode**: Cleaning DerivedData will require rebuilding projects on next open.

4. **First Run**: Always use `--dry-run` first to see what would be deleted.

## 🐧 Linux Variant

`cleanup-disk-linux` targets Arch/CachyOS with GNOME. Same options as the macOS script (`--dry-run`, `--common`, `--all`). It delegates to each tool's own cleaner where one exists, and only uses `rm -rf` on plain download/build caches.

| Category | What runs | `--common` |
|----------|-----------|:---:|
| **BleachBit** | `bleachbit --clean --preset` with the cleaners saved in `~/.config/bleachbit/bleachbit.ini` (browser/app caches, thumbnails, trash). Skipped if no preset is saved or the GUI is open. Keep these BleachBit cleaners off: `pacman` (runs `paccache -rk0` without root), `deepscan` (walks all of `~`, rclone mounts in `~/Cloud` included), `system.tmp` (`/tmp` is tmpfs, so no disk gain, and it deletes any closed file there, running Claude sessions' files included) | ✓ |
| **Python** | `uv cache clean`. If a `uv`/`uvx` process is running (it holds the cache lock and runs from the cache) it lists them and asks to use `--force`: skipped with `--common`, forced with `--all` | ✓ |
| **AUR build caches** | `~/.cache/paru/clone`, `~/.cache/makepkg`, `~/.cache/Shelly` | ✓ |
| **pacman cache** | `paccache -rk2` (keep 2 versions) + `paccache -ruk0` (drop uninstalled). Needs `sudo` | ✓ |
| **Node** | `npm cache clean`, `pnpm store prune` on `~/.local/share/pnpm/store` (the store on `/`), `~/.cache/pnpm` metadata, `~/.bun/install/cache` | ✓ |
| **Apps** | Spotify cache, winetricks downloads | ✓ |
| **Docker** | `docker image prune -a` (all images not used by a container) + `docker builder prune` (unused build cache) | prompt |
| **Java/Dart** | `~/.gradle/caches`, `~/.m2/repository`, `~/.dartServer` (analysis server cache) | prompt |
| **Rust** | `target/` build dirs under `~/repos` (found by cargo's `CACHEDIR.TAG`, so other dirs named `target` are left alone), then `~/.cargo/registry`, `~/.cargo/git` (never `~/.cargo/bin`) | prompt |
| **psd** | `psd clean`: deletes every `*-crashrecovery-*` copy that profile-sync-daemon leaves next to a browser profile after an unclean shutdown, recent ones included | prompt |
| **Snapshots** | Report only: lists snapper snapshots of `/` with no cleanup algorithm (taken by hand, they never expire) older than 30 days, with the command to delete them. Needs `sudo`, deletes nothing | ✓ |

Deliberately never touched:

- `~/.cache/rclone` — VFS cache of active rclone mounts; may hold writes not yet uploaded
- `~/.cache/chroma` — claude-mem search index
- Browser profiles, cookies, sessions — BleachBit preset only selects caches; `~/.cache/ms-playwright-mcp` holds Playwright MCP Chrome profiles
- `~/.claude` sessions, file history and plugin cache
- `/tmp` — tmpfs, cleared on reboot

Requires: `bleachbit`, `pacman-contrib` (for `paccache`), `bc`. Every other step is skipped when its tool is missing.

## License

MIT License - Feel free to use and modify as needed.

## Acknowledgments

Inspired by the need to reclaim disk space on development machines without manually hunting for cache directories.
