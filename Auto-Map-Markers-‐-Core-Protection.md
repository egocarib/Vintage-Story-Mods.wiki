# Core Protection

Auto Map Markers includes a built-in `_core.json` file that defines markers for vanilla Vintage Story content. These core entries are protected to ensure a consistent experience for mod users.

## What Is Protected

Every entry in `_core.json` and all of its asset paths are protected. This includes:

- All top-level entries (Resin, Berries, Flowers, ore entries, Traders, etc.)
- All sub-entries within expandable entries (individual berries, individual fruit trees, individual traders, etc.)
- All asset path patterns used by any core entry (e.g. `log-resin-*`, `fruitingbush-*-blueberry-*`, `ore-*-malachite-*`)

## Conflict Detection

When an addon definition file is loaded, each entry's `AssetPaths` are checked against the set of core asset paths. The check uses **wildcard-aware overlap detection** — not just exact string matching.

Two patterns conflict if there is any possible string that both patterns could match. For example:

| Addon Pattern | Core Pattern | Conflict? | Why |
|---------------|--------------|-----------|-----|
| `fruittree-oak-*` | `fruittree-*` | Yes | `fruittree-oak-harvest` matches both |
| `log-resin-oak` | `log-resin-*` | Yes | The literal string matches the wildcard pattern |
| `ore-chalk-malachite-rich` | `ore-*-malachite-*` | Yes | The literal matches the wildcards |
| `mymod-crystal-*` | `log-resin-*` | No | No string can match both |
| `looseores-mythril-*` | `looseores-malachite-*` | No | The fixed portions differ |

## What Addons Cannot Do

### Override Core Entries

If an addon defines an entry with the same `Label` as a core entry, the addon entry is ignored. Core entries always take precedence.

### Use Overlapping Asset Paths

If any asset path in an addon entry overlaps with any core asset path, the **entire addon entry** is skipped with a log message:

```
Addon 'mymod:markers.json' entry 'mymod:oak-trees' conflicts with core asset paths - skipped.
Conflicts: 'fruittree-oak-*' overlaps core 'fruittree-*'
```

This prevents two entries from fighting over the same blocks. If you need to add detection for blocks that core already covers, use [patches](Auto-Map-Markers-‐-Patching-Definitions) instead.

## What Addons Can Do

- **Add new entries** in any category, as long as the asset paths don't overlap with core
- **Patch existing entries** to add new asset paths or sub-entries (see [Patching Definitions](Auto-Map-Markers-‐-Patching-Definitions))
- **Add sub-entries** to core expandable entries via patches (e.g. adding a new trader type)
- **Make core entries expandable** by patching sub-entries onto non-expandable core entries

## Addon-to-Addon Conflicts

Core protection only applies to `_core.json` entries. Between addon files, there is no overlap checking. If two addon mods define entries with the same `Label` in the same category, the **last loaded entry wins**.

Addon definition files from the asset system are loaded in alphabetical order by their full asset path (e.g. `mod1:config/automapmarkers/a.json` loads before `mod2:config/automapmarkers/b.json`). When an entry is overridden, a log message is emitted:

```
Entry 'mymod:crystal-lamp' from 'othermod:config/automapmarkers/markers.json' overrides entry from 'mymod:config/automapmarkers/markers.json' in category 'Miscellaneous'.
```

To avoid conflicts with other addons, use your mod's domain prefix in labels (e.g. `mymod:crystal-lamp` rather than just `crystal-lamp`).

## See Also

- [Addon Definitions Guide](Auto-Map-Markers-‐-Addon-Definitions) — creating new marker entries
- [Patching Definitions](Auto-Map-Markers-‐-Patching-Definitions) — safely extending core entries
