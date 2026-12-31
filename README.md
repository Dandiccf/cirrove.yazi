# cirrove.yazi

**(Linux-only)** Check cloud file offline availability, pin or unpin files and folders offline, open verified provider pages, and inspect or manage cloud sharing links inside [Yazi](https://github.com/sxyazi/yazi) — locally on the desktop or headless over SSH.

Works with [Cirrove](https://cirrove.org) (`cirroved` FUSE mounts for OneDrive & SharePoint, Google Drive, Dropbox, Nextcloud, S3, WebDAV, and experimental iCloud Drive, plus any v1 `ext.<vendor>.<name>` external provider plugin).

> **Note:** `cirrove.yazi` inspects and controls existing Cirrove mounts through the local `cirroved` control socket. Accounts mount read-only by default unless you explicitly enable writes in Cirrove.

## Requirements

- Linux with [Cirrove](https://github.com/Dandiccf/cirrove#install-cirrove) (`cirrove` 0.9.1+) running as your user (`cirrove status`)
- Yazi `25.x` or `26.x`
- Python 3 (`/usr/bin/python3`)
- Optional: `cirrove-desktop` on graphical sessions if you want `g c s` to open the native GTK4 sharing confirmation dialog

## Installation

Install with Yazi's built-in package manager:

```sh
ya pkg add Dandiccf/cirrove
```

*(Alternatively, if you installed the native `cirrove` Arch, Ubuntu 24.04/26.04, or Fedora 43/44/45 package, you can also enable the bundled copy offline via `/usr/lib/cirrove/cirrove-yazi-plugin enable`.)*

## Configuration

Add the status-bar indicator to `~/.config/yazi/init.lua`:

```lua
require("cirrove"):setup()
```

Add keybindings to `~/.config/yazi/keymap.toml` (merge into your existing `[mgr]` / `prepend_keymap` array if present):

```toml
[mgr]
prepend_keymap = [
  { on = ["g", "c", "p"], run = "plugin cirrove pin",             desc = "Keep offline" },
  { on = ["g", "c", "u"], run = "plugin cirrove unpin",           desc = "Release direct pin" },
  { on = ["g", "c", "o"], run = "plugin cirrove open-in-browser", desc = "Open in browser" },
  { on = ["g", "c", "s"], run = "plugin cirrove share",           desc = "Manage sharing" },
  { on = ["g", "c", "i"], run = "plugin cirrove share-status",    desc = "Inspect sharing" },
  { on = ["g", "c", "r"], run = "plugin cirrove refresh",         desc = "Refresh availability" },
]
```

Optional per-row labels in `~/.config/yazi/yazi.toml`:

```toml
[mgr]
linemode = "cirrove"
```

If you only want the linemode without the status-bar badge, pass `require("cirrove"):setup({ status_bar = false })`. Additional options: `side = Status.LEFT`, `order = 500`, and `socket = "/absolute/path/to/control.sock"`.

## Status Badges

| Badge | Meaning |
| --- | --- |
| `Kept` | Pinned file is resident in cache, or folder has an active offline pin. |
| `Fetching` | Covered by an offline pin while blocks are still downloading. |
| `On demand` | Indexed and streamable on demand; unpinned blocks may be evicted. |
| `Syncing` | Drive is starting, refreshing, or uploading a queued local change. |
| `Attention` | Check `cirrove status` or the Cirrove window for sign-in or conflict recovery. |

Badge queries read only from Cirrove's local SQLite index without hydrating remote file bytes, coalescing navigation bursts in batches of up to 200 visible paths. Over headless SSH (when `WAYLAND_DISPLAY` and `DISPLAY` are unset), `g c o` and `g c s` display verified URLs and sharing options directly inside Yazi notifications.

## License

[Apache-2.0](LICENSE) — see [Cirrove Yazi documentation](https://github.com/Dandiccf/cirrove/blob/main/docs/yazi.md) for full details.
