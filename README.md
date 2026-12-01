<img src="assets/icon.svg" width="64" height="64" alt="">

# DiskMosaic

[![CI](https://github.com/divyanshchandhok/diskmosaic/actions/workflows/ci.yml/badge.svg)](https://github.com/divyanshchandhok/diskmosaic/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A fast disk space analyser for Linux, macOS and Windows, written in Rust.
It's modelled on [WizTree](https://diskanalyzer.com): one quick scan, then a
tree view, a cushion treemap and a searchable file list that all respond
instantly.

![Tree view and treemap](docs/screenshot-tree.png)

The disk is scanned once, in parallel, into a compact in-memory index. The
tree view, treemap, file list, search, filters and duplicate finder all work
from that index and never touch the disk again.

## Why it's fast on NTFS

On NTFS drives (Windows, and Linux `ntfs3`/`ntfs-3g` mounts) DiskMosaic
reads the Master File Table directly, the same technique WizTree uses,
instead of walking folders. That's one mostly sequential read, and it skips
the free parts of the MFT using `$MFT:$BITMAP`.

| 700k-entry NTFS USB hard disk, cold cache | time |
|---|---|
| Folder walk | 262 s |
| MFT read | 17 s (disk-bound) |
| Rescan, warm cache | 0.3–1 s |

On Linux, reading the raw device needs root. DiskMosaic asks for your
password once per session and streams only the MFT through a small helper
(`diskmosaic --mft-dump DEV`). It can also install a udev rule that gives
the logged-in user access to NTFS partitions (`uaccess`), after which no
prompt is needed. When you scan a folder on a spinning NTFS disk, DiskMosaic
walks it for up to 2 seconds and switches to the MFT if it turns out to be
big.

The headless CSV export was checked row for row against WizTree 4.33's own
MFT scan of the same drive (700,604 rows). Sizes, allocated sizes (including
alternate data streams), modification dates and attribute values all match.

## Features

- **Tree view**: % of parent, size, allocated size, item/file/folder counts,
  dates and attributes, "[N Files in …]" grouping, and a file type panel
- **Treemap**: cushion shading (WizTree's model), zoom, hover, labels, free
  space, and PNG export
- **File view**: search every file using WizTree's syntax (wildcards, `|` for
  OR, `!` for NOT, `>1gb`, dates, `=folder`, `namelen>`, `\regex\`,
  `dupcount>`), plus duplicate detection
- **Filters and export**: scan-result filters, CSV/TSV export and import
  (WizTree-compatible), and file type export
- **Live updates**: file system monitoring keeps the results current; delete,
  move to trash, rename, copy, open, reveal in file manager and open a
  terminal from the app
- **Themes**: nine themes plus Auto, 11 accent colours, ten treemap colour
  schemes and a custom palette
- **Translations**: drop WizTree's `locale/<lang>/LC_MESSAGES/default.po`
  folders next to the executable

![File view search](docs/screenshot-files.png)

## Install

Prebuilt binaries for Linux (x86_64), Windows (x86_64) and macOS (Apple
Silicon) are attached to each [release](https://github.com/divyanshchandhok/diskmosaic/releases).

To build from source you'll need Rust 1.95 or later. On Linux you'll also
need the GTK 3 and xkbcommon development headers (`libgtk-3-dev
libxkbcommon-dev` on Debian/Ubuntu, `gtk3 libxkbcommon` on Arch).

```sh
git clone https://github.com/divyanshchandhok/diskmosaic
cd diskmosaic
cargo build --release
./target/release/diskmosaic [PATH...]
```

Or install it into `~/.cargo/bin`:

```sh
cargo install --git https://github.com/divyanshchandhok/diskmosaic
```

`mimalloc` is a default feature. Build with `--no-default-features` to use
the system allocator instead.

Settings are stored in your platform's config directory. For a portable
setup, create an empty `diskmosaic.json` next to the executable and it will
be used instead.

## How it works

- **Flat index** (`src/model.rs`): every file and folder is a fixed-size
  `Node` in one `Vec`, addressed by a `u32` id. Names live in one byte
  arena (plus a lower-cased copy for search), and children are stored in a
  CSR-style index pre-sorted by size, so the views never sort at draw time.
- **Parallel walker** (`src/scan.rs`): directory reads run on a thread pool
  while a single collector appends results, so parents always precede their
  children and aggregation is one reverse pass. Hard links are counted once,
  and btrfs subvolumes are treated as part of the same volume.
- **MFT reader** (`src/ntfs.rs`): parses the NTFS boot sector, applies
  update-sequence fixups, decodes data runs and attribute lists, and builds
  the tree straight from FILE records. On Linux the only code that runs as
  root is a small helper that streams raw MFT bytes to the unprivileged UI.
- **Cushion treemap** (`src/treemap.rs`): squarified layout plus
  van Wijk/van de Wetering cushion shading, rendered in parallel horizontal
  bands on the CPU.
- **Live updates** (`src/ui/monitor.rs`): file system events are coalesced
  and only the affected folders are rescanned and grafted back into the
  index.

## Command line

WizTree-style options work for headless export. For example:

```sh
diskmosaic / /export=disk.csv /exportfolders=0 /filter="*.mp4|*.mkv"
diskmosaic /home /treemapimagefile=home.png /treemapimagewidth=3840 /treemapimageheight=2160
```

Run `diskmosaic --help` for the full list. `--name=value` works too.

## Development

```sh
cargo test --release
# Offscreen screenshots of every screen into target/snapshots:
WT_SNAP_PATH=/usr cargo test --release snapshots -- --ignored
# Timing of search / treemap / filter / duplicates:
WT_SNAP_PATH=$HOME cargo test --release bench_views -- --ignored --nocapture
```

## License

[MIT](LICENSE). The bundled Inter font is under the SIL Open Font License;
see [`assets/fonts/Inter-LICENSE.txt`](assets/fonts/Inter-LICENSE.txt).

DiskMosaic is an independent project and isn't affiliated with or endorsed
by WizTree or Antibody Software. "WizTree" is used only to describe
compatibility.

Created in [T3 Code](https://t3.codes).
