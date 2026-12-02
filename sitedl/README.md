# 🕸️ Site Downloader

Mirrors a whole website for offline browsing (HTML, CSS, JavaScript, images) into a folder you pick with [fzf](https://github.com/junegunn/fzf) **before** the download starts.

It runs the same `wget` call as [AhmadIbrahiim/Website-downloader](https://github.com/AhmadIbrahiim/Website-downloader), without the web server and the Node.js dependencies. The result is a folder; `--zip` also packs it into an archive:

```bash
wget --mirror --convert-links --adjust-extension --page-requisites --no-parent <url>
```

## Requirements

- Bash 4+, [fzf](https://github.com/junegunn/fzf), **GNU** wget (BusyBox wget lacks the mirroring options)
  - Arch/CachyOS: `pacman -S fzf wget`
  - macOS: `brew install fzf wget`
- For `--zip`: `zip`, or `bsdtar` as a fallback (`pacman -S zip`; both ship with macOS)

## Usage

```bash
sitedl [-z|--zip] <url> [extra wget options...]
```

1. The picker lists `.` (the root itself) and the folders up to two levels below the root, hidden ones excluded.
2. Pick one, or type a name that matches nothing to create it (`clients/acme` works too).
3. wget writes the site into `<destination>/<host>/`, and the script prints the path and the `index.html` to open.
4. With `-z`/`--zip`, it also writes `<destination>/<host>.zip` next to the folder, which stays.

```bash
sitedl https://example.com
sitedl --zip https://example.com                    # folder + example.com.zip
sitedl example.com/docs/ --wait=1 --random-wait     # polite: pause between requests
sitedl example.com --quota=200m -e robots=off        # cap the size; ignore robots.txt
SITEDL_ROOT=~/Archive sitedl https://example.com
```

Options go before the URL. Without a scheme, `https://` is assumed. Anything after the URL goes straight to wget.

## Destination root

The picker does **not** browse every disk: it only works inside one base folder, the root.

- **Root:** `$SITEDL_ROOT` if set, else your XDG Downloads folder (`xdg-user-dir DOWNLOAD`, e.g. `~/Scaricati` on an Italian desktop), else `~/Downloads`.
- **Listed:** the root itself (`.`) and its folders up to two levels deep, hidden ones excluded.
- **New folders:** typing a name that matches nothing creates it, always inside the root.
- **Rejected:** absolute paths (`/mnt/...`) and anything containing `..`, so a typo can never write outside the root.

To save elsewhere, change the root, either for a single run or for good.

```bash
# One run only
SITEDL_ROOT=/run/media/me/Data/Archive sitedl https://example.com
```

## Installation

Add the alias and, optionally, a default root to your shell startup file (`~/.zshrc` or `~/.bashrc`), then open a new terminal or `source` the file:

```bash
# sitedl: website mirror (https://github.com/LPdsgn/bin)
alias sitedl="$HOME/repos/bin/sitedl/sitedl"
export SITEDL_ROOT="$HOME/Archive/Sites"     # optional: default picker root
```

- `SITEDL_ROOT` must point to an existing folder: the script stops with `destination root not found` otherwise (`mkdir -p` it first).
- Without the `export` line, the root is your Downloads folder.
- A `SITEDL_ROOT=...` written before the command still wins over the exported value for that run.

## Notes

- **Exit code 8 is not a failure here.** wget returns it whenever the server answers with an error, which on real sites usually means a few missing assets. The script trusts the files on disk: it fails only when nothing was saved.
- **Running it again on the same site updates the mirror** instead of starting over (`--mirror` turns on timestamping). With `--zip`, the archive is rebuilt from scratch, so it never keeps files the updated mirror dropped.
- **Sites that build their pages with JavaScript** (single-page apps) mirror as an empty shell: wget does not run scripts.
- `robots.txt` is honoured by default, and so is the server: add `--wait`/`--random-wait` for large sites.
