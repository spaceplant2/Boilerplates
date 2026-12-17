[:m: Main](/README.md) [:arrow_left: Back](Ansible_controller.md)

# Inventory Tools

## 1. Inventory Snapshot and Visualization

The script `inventory-snapshot.sh` takes an Ansible inventory source - either a single YAML file or a directory of inventory fragments - processes it through `ansible-inventory-grapher` and produces three timestamped artifacts. All three items are named with the same date stamp, so repeated runs accumulate history rather than overwriting previous snapshots. The inventory source may be a single file or a directory- Ansible merges directory fragments automatically, which means a multi-file inventory can be snapshotted in one call.

| Artifact                 | Format          | Description                                                 |
| ------------------------ | --------------- | ----------------------------------------------------------- |
| `<base>-YYYY-MM-DD.json` | JSON            | The complete resolved inventory, exactly as Ansible sees it |
| `<base>-YYYY-MM-DD.dot`  | Graphviz source | A text description of the inventory topology                |
| `<base>-YYYY-MM-DD.svg`  | Vector image    | A rendered diagram of that topology                         |

The three artifacts serve two different purposes, and it helps to keep them distinct.

### Re-Creatable

The files are all retained so that the representations for a snapshot can be regenerated from the original data. The helps to protect against fiel corruption and also allows the representations to be built in a different format if that is required.

### Drift tracking

The JSON file is the authoritative record. `ansible-inventory --list` resolves the entire inventory - groups, hosts, and all host variables - into one document. Because it is plain text, two snapshots from different dates can be compared directly:

```bash
diff inventory-2026-12-15.json inventory-2026-12-16.json
```

This surfaces exactly what changed between runs: hosts added or removed, groups created or emptied, variables altered. It is the reliable, machine-readable signal for "has my inventory drifted?" and can be committed to version control, attached to a report, or fed into a CI check.

### Visual review

The SVG is a rendered diagram of the same inventory. It is useful when you want to look at the topology rather than diff it - for documentation, for a quick orientation when returning to an unfamiliar inventory, or for sharing with someone who does not want to read JSON.

I chose SVG over PNG because it is vector-based: the diagram stays sharp at any zoom level. Inventories with many hosts produce large graphs, and a browser can pan and zoom an SVG without pixelation. The `.dot` source is kept alongside because it is the actual diagram description - it can be re-rendered into PNG, PDF, or any other Graphviz format later without re-running the grapher.

## Scope and Limitations

It is worth being clear about what the script is and is not, because the grapher in particular is easy to overestimate.

**It snapshots and displays; it does not analyze.** The grapher generates a tree diagram of the group hierarchy. It does not merge a host that appears in multiple groups into a single shared node, so the diagram cannot answer "which hosts belong to more than one group." That question is better answered by comparing group membership in the JSON snapshot, or by a short script that inverts the `--list` output.

**One source per run.** The script handles one inventory source (file or directory) per invocation. If you maintain several independent inventories, run the script once per source - each will produce its own set of timestamped artifacts. A single unified map across independent inventories is not something the grapher produces.

**Empty inventories are handled gracefully.** A file that fails to parse is skipped with a non-zero exit; a file that parses but contains no hosts still gets a JSON snapshot, but graphing is skipped because the grapher cannot render an inventory with no hosts.

## Relationship to Built-in Ansible Tools

Ansible's own `ansible-inventory` command already provides the two things the script builds on:
- `ansible-inventory --list` - the JSON snapshot
- `ansible-inventory --graph` - an ASCII tree view of the hierarchy

The script's contribution is not new capability but **consistency and archival**: it wraps those commands with timestamped filenames, a host-count gate, and the Graphviz rendering step, so that repeated runs form a usable history rather than one-off output. If you only need a quick look at the hierarchy, `ansible-inventory --graph` is faster and has no dependencies. The script is for when you want a record of what the inventory looked like on a given day, and a shareable diagram alongside it.

## Summary

- **JSON snapshot** is the data foundation for drift tracking - diff two dates to see what changed.
- **SVG diagram** is the human-facing view - useful for documentation and orientation, not for cross-group membership analysis.
- **The script** makes both repeatable and timestamped, so the output accumulates into a history rather than being overwritten.

## 2. Ansible Roster Plugin

Ansible Roster is an **inventory input plugin** — it changes how you write inventory files and is an alternative to Ansible's standard YAML inventory format. It was written with the **debops** project in mind.

## Core Design: Host-Centric

Standard Ansible inventory is group-centric: define groups first, then list hosts inside them. Roster inverts this: **list hosts first, then apply groups to each host**. A roster file must include `plugin: roster` to be recognized, and the plugin must be enabled in `ansible.cfg` under `[inventory] enable_plugins`.

## What It Offers

### Host Ranges and Regex Expansion

The headline feature. Hostnames can be declared with range or regex syntax and are expanded automatically:

```yaml
plugin: roster
hosts:
  # Generates sql-0.example.com through sql-9.example.com
  sql-[0:9].example.com:
  # Generates frontend.example.com and backend.example.com
  (front|back)end.example.com:
```

### Explicit File Inclusion

Instead of Ansible's default behavior of scanning and including every file in an inventory directory, roster **only includes files you explicitly list**. Globbing is supported:

```yaml
plugin: roster
include:
  - distrib/debian.yml
  - hosts/*.yml
```

### Variable Merging

Variables declared as lists are appended rather than replaced, which differs from standard Ansible inventory variable precedence behavior.

### Group Inheritance with Host-Centric Syntax

Groups can have `parents`, and hosts are assigned to multiple groups. Variable precedence follows inheritance:

```yaml
plugin: roster
groups:
  buster:
    parents:
      - debian
hosts:
  desktop01.internal.example.com:
    groups:
      - desktops
      - buster
```

