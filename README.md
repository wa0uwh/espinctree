<!-- Authors: Grok and Eldon R. Brown - WA0UWH -->

# espinctree

**By Eldon R. Brown - WA0UWH, with Grok**

`espinctree` shows the `!include` structure of an ESPHome configuration as a tree,
in the style of the Linux `tree` command. It follows `!include`,
`!include_dir_*` and `packages` recursively, so you can see at a glance which
shared files each device pulls in, which shared files nothing uses, and which
includes are broken.

## Why

Once an ESPHome setup grows past a few devices, much of the configuration moves
into shared include files (packages, common network settings, sensor modules),
and those files include other files. Drawing that structure by hand, for example
in a diagram tool, quickly becomes too large to follow. `espinctree` prints it
directly from the files, so it is always current, and it can be trimmed to the
devices that are actually in use.

Features:

- By default, names are shown as basenames with folders as tree nodes, like
  the `tree` command, so each line is identified by its place in the tree.
  `-f` shows full relative paths (`./path` style), which can be
  Ctrl-clicked in the VS Code / Studio Code Server terminal.
- In the default folder view, at every level files come first (sorted by
  name), then folders (sorted). `-D` puts folders first instead. With `-f`,
  roots in the start folder come first, then roots in subfolders (sorted by
  path within each depth); `-f -D` keeps plain path order.
- In directory mode only top files are listed as roots: files that no other
  file in the listed subtree includes. `-a` lists all files as roots.
- Consecutive identical sibling includes collapse to one line with `(xN)`.
- Markers flag problems: `[MISSING]`, `[unresolved]`, `[CYCLE]` and more.
- `-t` trims the listing to active devices, `-r` shows which devices use a
  file, `-o` lists unused (orphan) shared files, and `-m` lists problems only.
- Honors `.gitignore` when git is available, and always skips editor swap files.

## Requirements

- `bash` (uses bash arrays; tested with bash 5.2)
- `awk`, `find`, `sort` (POSIX; GNU and BusyBox 1.37 tested, e.g. the Home
  Assistant SSH add-on)
- `git` is optional. It is used to find the esphome config folder and to honor
  `.gitignore`. Without git, the built-in skip rules apply.

No Python or other packages are needed.

## Install

`espinctree` is a single script. Copy it into a folder on your `PATH` and make it
executable.

### Linux (generic)

~~~bash
git clone https://github.com/WA0UWH/espinctree.git
cd espinctree
mkdir -p ~/.local/bin
cp espinctree ~/.local/bin/
chmod 755 ~/.local/bin/espinctree
espinctree -h
~~~

If `~/.local/bin` is not on your `PATH`, add
`export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc`.

### Home Assistant (SSH / Terminal add-on or Studio Code Server)

In the Home Assistant terminal (the Terminal & SSH add-on, or the terminal in
the Studio Code Server add-on), copy `espinctree` into a folder on your `PATH`.
For example, a local tools folder such as `/config/esphome/lbin`:

~~~bash
mkdir -p /config/esphome/lbin
cp espinctree /config/esphome/lbin/
chmod 755 /config/esphome/lbin/espinctree

# put lbin on PATH for this shell (or add the line to your shell startup file)
export PATH="/config/esphome/lbin:$PATH"

cd /config/esphome
espinctree -t
~~~

If you do not want to change `PATH`, run it by its full path, for example
`/config/esphome/lbin/espinctree -t`.

Tip: add a short alias or symlink if you like, e.g. `ln -s espinctree treeInc`.

## Usage

~~~text
espinctree [-f] [-a] [-D] [-L N] [-d N] [-t] [-m] [-o] [-r FILE] [-R DIR] [-h] [file.yaml | directory ...]
~~~

| Argument / option | What it does |
| --- | --- |
| (no argument) | Start at `.`: one root `.` with the folders and top files under it. |
| `file.yaml` | That file as the root, its includes as branches. |
| `directory` | That directory as the root (sorted). |
| several arguments | One root each, with a blank line between roots. |
| shell glob, e.g. `lab-blinker-*` | The shell expands it to matching files; each becomes its own root, so `espinctree lab-blinker-*` shows one tree per matching device (in `demo/`, try `espinctree *-sensor.yaml`). |
| `-L N` | Directory walk depth, like `tree` (1 = start directory only). |
| `-d N` | Maximum include depth (1 = direct includes only). |
| `-f` | Full relative paths: the flat layout, each node as a path relative to the current directory (`./path` style). |
| `-b` | No-op, kept for compatibility: same as the default basename view. |
| `-a` | All files as roots: in directory mode also list files that another file in the start subtree includes (the old behavior). |
| `-D` | Folders first: in the default folder view, at every level list folder nodes before files (the order used before rev 20261214:1125). By default files come first (sorted by name), then folders (sorted). With `-f` (flat list), `-D` keeps plain path order instead of shallower files first. |
| `-t` | Trim to active devices (see below). |
| `-r FILE` | Reverse: `FILE` as the top line, then each active device that includes it (directly or indirectly), with the chain down to it, and a device count. |
| `-o` | Orphans: yaml files in subfolders under the esphome config folder that no active device uses, with a count. `OLD/` and `TESTS/` folders are skipped. |
| `-m` | Problems only: `[MISSING]`, `[CYCLE]` and `[unresolved]`, each with the chain from its root. Combine with `-t` to check active devices only. |
| `-R DIR` | Use `DIR` as the esphome config folder (overrides `ESPINCTREE_ROOT`). |
| `-h`, `--help` | Show help. |

### Esphome config folder (root)

`-t`, `-r` and `-o` need to know the esphome config folder. The first match wins:

1. `-R DIR`, or the `ESPINCTREE_ROOT` environment variable.
2. The git top folder, if it has top-level yaml files. If the current folder is
   that git top and contains a nested `esphome/` git repository with top-level
   yaml (for example Home Assistant `/config` with `/config/esphome`), that
   `esphome/` folder is used.
3. Walking up to the first folder holding `secrets.yaml` or `.esphome/`.
4. The current folder.

### Display modes and top files

- Default view: basenames. In directory mode the root files are grouped under
  folder nodes (for example `Boards/` -> `esp01_1m/` -> `base.yaml`);
  include children under a file show the basename.
- Order: at every level of the folder view, files come first (sorted by
  name), then folders (sorted). `-D` lists folders first, then files.
- `-f`: full relative paths in the flat layout (one root branch per file).
- Top files: in directory mode, with or without `-t`, only files that no
  other listed file in the start subtree includes are shown as roots. With
  `-t` this is decided among the used files. `-a` lists all files as roots.
- `-r`, `-o` and `-m` are lookup outputs and always show full relative
  paths, in the default view and with `-f`.
- `espinctree -h` describes every option.

### Active devices (`-t`)

Active devices are the top-level `*.yaml` / `*.yml` files in the esphome config
folder that have a top-level `esphome:` line, except `A_README.yaml`,
`secrets.yaml`, names starting with `.` or `_`, backup names and files ignored
by `.gitignore`.

- From the root: one tree per active device.
- From a subfolder: only the yaml files there that an active device uses
  (directly or indirectly).
- With a file: shown only if an active device uses it.
- From a parent of the root (e.g. `/config`): as from the root.

### .gitignore

If git is available and the esphome config folder is a git work tree, files and
folders that git ignores are skipped in every listing mode (plain walk, `-t`,
`-r`, `-o`, `-m`). If the start folder or file is itself inside an ignored path,
nothing below it is filtered. Include targets are still followed and shown even
if ignored, marked `[ignored]`. Without git or a repository, only the built-in
skips apply.

Directory walks always skip `secrets.yaml`, `.esphome/`, `archive/`, `TEMP/`,
`.git/`, `_private*`, any file or folder with "bak" or "backup" in its name,
dot-files and editor swap/temp files (`.*.swp`, `.*.swo`, `*~`, `.#*`).

Include lists are cached in memory for one run only; nothing is kept between runs.

### Markers

| Marker | Meaning |
| --- | --- |
| `[MISSING]` | Target file or directory does not exist. |
| `[unresolved]` | Path contains a substitution such as `${var}`. |
| `[CYCLE]` | File is already on this include chain (not followed). |
| `[remote]` | Remote package (`github://`, `http(s)://`, `url:`/`files:`); not followed. |
| `[no file:]` | Block `!include` with no `file:` line. |
| `(dir)` | Directory include (`!include_dir_*`). |
| `[ignored]` | Included file or folder is listed in `.gitignore`. |

## Demo config

The `demo/` folder is a small made-up ESPHome configuration used for the
samples below:

~~~text
demo/
├── living-room-sensor.yaml   device (esphome: block)
├── kitchen-sensor.yaml       device
├── garage-door.yaml          device; status LED included twice -> (x2); missing include
├── porch-light.yaml          device; include with ${motionType} -> [unresolved]
├── secrets.yaml.example      placeholders only
├── .gitignore
└── common/
    ├── base.yaml             includes network/* and status_led.yaml
    ├── status_led.yaml
    ├── network/              wifi.yaml, api.yaml, ota.yaml
    ├── sensors/              dht22.yaml, sht30.yaml, pir.yaml, bme280.yaml (orphan)
    └── OLD/wifi_v1.yaml      old version, skipped by -o
~~~

All samples below were produced by running `espinctree` inside `demo/`.

## Sample output

All samples were produced by running `espinctree` inside `demo/`.

### Plain: `espinctree`

Default view: folders as tree nodes, top files only as roots. Shared files that
a device includes (such as `common/base.yaml` and the files under
`common/network/`) appear under the files that include them, not as separate
roots.

~~~text
.
├── garage-door.yaml
│   ├── base.yaml
│   │   ├── wifi.yaml
│   │   ├── api.yaml
│   │   ├── ota.yaml
│   │   └── status_led.yaml
│   ├── status_led.yaml (x2)
│   └── garage_cover.yaml [MISSING]
├── kitchen-sensor.yaml
│   ├── wifi.yaml
│   ├── api.yaml
│   └── sht30.yaml
├── living-room-sensor.yaml
│   ├── wifi.yaml
│   ├── api.yaml
│   └── dht22.yaml
├── porch-light.yaml
│   ├── base.yaml
│   │   ├── wifi.yaml
│   │   ├── api.yaml
│   │   ├── ota.yaml
│   │   └── status_led.yaml
│   ├── pir.yaml
│   └── common/sensors/${motionType}.yaml [unresolved]
└── common/
    ├── OLD/
    │   └── wifi_v1.yaml
    └── sensors/
        └── bme280.yaml
~~~

### Folders first: `espinctree -D`

`-D` shows the same tree with folder nodes before files at every level.

~~~text
.
├── common/
│   ├── OLD/
│   │   └── wifi_v1.yaml
│   └── sensors/
│       └── bme280.yaml
├── garage-door.yaml
│   ├── base.yaml
│   │   ├── wifi.yaml
│   │   ├── api.yaml
│   │   ├── ota.yaml
│   │   └── status_led.yaml
│   ├── status_led.yaml (x2)
│   └── garage_cover.yaml [MISSING]
├── kitchen-sensor.yaml
│   ├── wifi.yaml
│   ├── api.yaml
│   └── sht30.yaml
├── living-room-sensor.yaml
│   ├── wifi.yaml
│   ├── api.yaml
│   └── dht22.yaml
└── porch-light.yaml
    ├── base.yaml
    │   ├── wifi.yaml
    │   ├── api.yaml
    │   ├── ota.yaml
    │   └── status_led.yaml
    ├── pir.yaml
    └── common/sensors/${motionType}.yaml [unresolved]
~~~

### Full paths, all files: `espinctree -f -a`

`-f` shows full relative paths in the flat layout, and `-a` lists every
yaml file as a root, including files that other files include.

~~~text
.
├── ./garage-door.yaml
│   ├── ./common/base.yaml
│   │   ├── ./common/network/wifi.yaml
│   │   ├── ./common/network/api.yaml
│   │   ├── ./common/network/ota.yaml
│   │   └── ./common/status_led.yaml
│   ├── ./common/status_led.yaml (x2)
│   └── ./common/garage_cover.yaml [MISSING]
├── ./kitchen-sensor.yaml
│   ├── ./common/network/wifi.yaml
│   ├── ./common/network/api.yaml
│   └── ./common/sensors/sht30.yaml
├── ./living-room-sensor.yaml
│   ├── ./common/network/wifi.yaml
│   ├── ./common/network/api.yaml
│   └── ./common/sensors/dht22.yaml
├── ./porch-light.yaml
│   ├── ./common/base.yaml
│   │   ├── ./common/network/wifi.yaml
│   │   ├── ./common/network/api.yaml
│   │   ├── ./common/network/ota.yaml
│   │   └── ./common/status_led.yaml
│   ├── ./common/sensors/pir.yaml
│   └── ./common/sensors/${motionType}.yaml [unresolved]
├── ./common/base.yaml
│   ├── ./common/network/wifi.yaml
│   ├── ./common/network/api.yaml
│   ├── ./common/network/ota.yaml
│   └── ./common/status_led.yaml
├── ./common/status_led.yaml
├── ./common/OLD/wifi_v1.yaml
├── ./common/network/api.yaml
├── ./common/network/ota.yaml
├── ./common/network/wifi.yaml
├── ./common/sensors/bme280.yaml
├── ./common/sensors/dht22.yaml
├── ./common/sensors/pir.yaml
└── ./common/sensors/sht30.yaml
~~~

### Trim to active devices: `espinctree -t`

One tree per active device.

~~~text
garage-door.yaml
├── base.yaml
│   ├── wifi.yaml
│   ├── api.yaml
│   ├── ota.yaml
│   └── status_led.yaml
├── status_led.yaml (x2)
└── garage_cover.yaml [MISSING]

kitchen-sensor.yaml
├── wifi.yaml
├── api.yaml
└── sht30.yaml

living-room-sensor.yaml
├── wifi.yaml
├── api.yaml
└── dht22.yaml

porch-light.yaml
├── base.yaml
│   ├── wifi.yaml
│   ├── api.yaml
│   ├── ota.yaml
│   └── status_led.yaml
├── pir.yaml
└── common/sensors/${motionType}.yaml [unresolved]
~~~

### Reverse: `espinctree -r common/network/wifi.yaml`

Which active devices include `common/network/wifi.yaml`, and through which chain.

~~~text
./common/network/wifi.yaml
├── ./garage-door.yaml
│   └── ./common/base.yaml
│       └── ./common/network/wifi.yaml
├── ./kitchen-sensor.yaml
│   └── ./common/network/wifi.yaml
├── ./living-room-sensor.yaml
│   └── ./common/network/wifi.yaml
└── ./porch-light.yaml
    └── ./common/base.yaml
        └── ./common/network/wifi.yaml
4 active device(s) include ./common/network/wifi.yaml
~~~

### Orphans: `espinctree -o`

Shared yaml files that no active device uses.

~~~text
./common/sensors/bme280.yaml
1 orphan(s) of 9 yaml file(s) in subfolders of the root (not used by any active device)
~~~

### Problems: `espinctree -m`

Only the `[MISSING]`, `[CYCLE]` and `[unresolved]` includes, with the chain
from each root.

~~~text
./garage-door.yaml
└── ./common/garage_cover.yaml [MISSING]

./porch-light.yaml
└── ./common/sensors/${motionType}.yaml [unresolved]
~~~

## License

MIT License. Copyright (c) 2026 Eldon R. Brown - WA0UWH. See [LICENSE](LICENSE).

<!-- End -->
