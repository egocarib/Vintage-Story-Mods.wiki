# Addon Definitions Guide

With addon files, you can create new marker definitions so that Auto Map Markers detects and marks additional blocks and entities.

## Overview

Auto Map Markers uses JSON definition files to know which blocks and entities should get map markers. The mod ships with a built-in `_core.json` that covers vanilla Vintage Story content. Additional definition files can add markers for custom or vanilla content that the core file doesn't cover.

Definition files can be loaded from two places:

1. **Mod assets** — for mod authors distributing definitions with their mod
2. **ModConfig folder** — for players who want to add personal markers without creating a mod

Both approaches use the same JSON format. Definitions from both sources are automatically discovered and merged into the marker system, and markers can be toggled on/off and customized through the Auto Map Markers GUI.

## Getting Started

### For Players (ModConfig Folder)

You can add your own marker definitions without creating a mod. Place `.json` definition files in the `MarkerDefinitions` folder inside your [Vintage Story data directory](https://wiki.vintagestory.at/VintagestoryData_folder). For example:

```
VintagestoryData/ModConfig/AutoMapMarkers/MarkerDefinitions/<filename>.json
```

> **Tip:** The `MarkerDefinitions` folder is created automatically when Auto Map Markers runs for the first time. You'll see a `_core.json` file there — that's the built-in definitions file. Don't edit it, since it gets overwritten every time the game loads the mod. Instead, create your own file with any name (e.g. `my-markers.json`).

Files in this folder are loaded alphabetically after any packaged mod addon definitions for Auto Map Markers. The JSON format is exactly the same — see [Minimal Example](#minimal-example) below to get started.

### For Mod Authors (Asset Folder)

Place your definition JSON file(s) in your mod's assets folder at:

```
assets/<your-mod-id>/config/automapmarkers/<filename>.json
```

For example, if your mod ID is `mymod`:

```
assets/mymod/config/automapmarkers/markers.json
```

You can use any filename and can split definitions across multiple files. All `.json` files in the `config/automapmarkers/` folder will be loaded.

### Minimal Example

Here is a minimal definition file that adds a single marker:

```json
[
  {
    "Category": "Other",
    "Entries": [
      {
        "Label": "mymod:crystal-lamp",
        "AssetPaths": ["crystallamp-*"],
        "Defaults": {
          "Enabled": true,
          "Title": "mymod:crystal-lamp",
          "Icon": "star1",
          "Color": "cyan",
          "Pinned": false,
          "CoverageRadius": 5
        }
      }
    ]
  }
]
```

This adds a marker for any block whose code starts with `crystallamp-`. It appears under the Other tab in the GUI. The label `mymod:crystal-lamp` doubles as a lang key, so you can provide a localized name in your mod's lang file. While you can also use plain language strings for Label, if you're distibuting your settings as a mod, you should prefer using lang keys with your mod domain prefix to avoid conflicts with other mods.

## JSON Format Reference

### Root Structure

The definition file is a JSON array of category objects:

```
[
  {
    "Category": "...",
    "Entries": [...],
    "Patches": [...]
  }
]
```

A single file can contain multiple categories.

### MarkerCategoryDef

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `Category` | string | yes | One of: `"Flora"`, `"Surface Ore"`, `"Deep Ore"`, `"Other"` (case-insensitive). Determines which GUI tab entries appear under. |
| `Entries` | array of [MarkerEntryDef](#markerentrydef) | no | New marker entries to add to this category. |
| `Patches` | array of [MarkerPatchDef](Auto-Map-Markers-‐-Patching-Definitions) | no | Patches to apply to existing entries in this category. |
| `RequiresAllMods` | array of string | no | Mod IDs that must **all** be loaded, or this whole category object (its entries and patches) is skipped. See [Requiring Other Mods](#requiring-other-mods). |
| `RequiresAnyMod` | array of string | no | Mod IDs of which **at least one** must be loaded, or this whole category object is skipped. See [Requiring Other Mods](#requiring-other-mods). |

### MarkerEntryDef

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `Label` | string | *(required)* | Unique identifier for this entry. Also used as a lang key for display name resolution. |
| `AssetPaths` | array of string | `[]` | Block/entity code patterns to match. Supports `*` as a wildcard. |
| `ExcludePaths` | array of string | `[]` | Patterns to exclude from matching. Any block matching both `AssetPaths` and `ExcludePaths` is excluded. |
| `TriggerType` | string | `"Default"` | When/how the marker fires. `"Default"` is the typical behavior for marking blocks, traders, and most objects; the specific marking mechanism is defined by mod settings. `"Mount"` causes the marker to be controlled by when the player mounts or dismounts a matching entity, such as a boat. Sub-entries inherit the parent's `TriggerType` if not set. See [Mount-Triggered Markers](#mount-triggered-markers). |
| `DynamicTitle` | bool | `false` | When `true`, created map markers will also include the matched block/entity's localized name in parentheses after the marker Title. Useful when a marker can match a variety of objects with different names. |
| `Defaults` | [MarkerDefaultsDef](#markerdefaultsdef) | *(see below)* | Default settings for this marker. |
| `ExpandableEntries` | array of MarkerEntryDef | `null` | Sub-entries that appear when the parent is expanded in the GUI. |
| `DefaultExpanded` | bool | `false` | Whether expandable entries are shown expanded by default (before the user changes it). |
| `RequiresAllMods` | array of string | `null` | Mod IDs that must **all** be loaded for this entry to exist. See [Requiring Other Mods](#requiring-other-mods). |
| `RequiresAnyMod` | array of string | `null` | Mod IDs of which **at least one** must be loaded for this entry to exist. See [Requiring Other Mods](#requiring-other-mods). |

### MarkerDefaultsDef

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `Enabled` | bool | `false` | Whether the marker is enabled by default. |
| `Title` | string | `null` | Default waypoint title. Resolved as a lang key if it contains a `:` prefix. |
| `Icon` | string | `"circle"` | Waypoint icon name. Uses icons from `textures/icons/worldmap/` in the game assets. |
| `Color` | string | `"black"` | Waypoint color. Any CSS/X11 named color or `#RRGGBB` hex code. An unrecognized color is logged as an error and black is used instead. |
| `Pinned` | bool | `false` | Whether the waypoint is pinned (always visible on map) by default. |
| `CoverageRadius` | int | `1` | Radius in blocks. A new marker won't be created if an existing one with the same title is within this radius. Prevents duplicate markers for clusters of the same block. |

> **Note:** All `Defaults` values are just initial defaults. Players can change every setting through the in-game GUI.

## Entry Types

### Standalone Entries

A standalone entry is the simplest type — it matches one or more block/entity patterns and creates a marker:

```json
{
  "Label": "mymod:magic-ore",
  "AssetPaths": ["magicore-*"],
  "Defaults": {
    "Enabled": true,
    "Title": "mymod:magic-ore",
    "Icon": "pick",
    "Color": "purple",
    "Pinned": false,
    "CoverageRadius": 9
  }
}
```

### Expandable Entries

An expandable entry has sub-entries that players can individually toggle. The parent entry's `AssetPaths` are matched when the parent is enabled. Each sub-entry has its own `AssetPaths` and settings.

This is useful when you have a family of related blocks (like different types of fruit trees) and want players to control them individually:

```json
{
  "Label": "mymod:enchanted-trees",
  "AssetPaths": ["enchantedtree-*"],
  "DynamicTitle": true,
  "Defaults": {
    "Enabled": true,
    "Title": "mymod:enchanted-trees",
    "Icon": "tree",
    "Color": "mediumpurple",
    "Pinned": false,
    "CoverageRadius": 6
  },
  "ExpandableEntries": [
    {
      "Label": "mymod:enchanted-tree-oak",
      "AssetPaths": ["enchantedtree-oak-*"],
      "Defaults": {
        "Enabled": true,
        "Title": "mymod:enchanted-tree-oak",
        "Icon": "tree",
        "Color": "mediumpurple",
        "Pinned": false,
        "CoverageRadius": 6
      }
    },
    {
      "Label": "mymod:enchanted-tree-willow",
      "AssetPaths": ["enchantedtree-willow-*"],
      "Defaults": {
        "Enabled": true,
        "Title": "mymod:enchanted-tree-willow",
        "Icon": "tree",
        "Color": "darkgreen",
        "Pinned": false,
        "CoverageRadius": 6
      }
    }
  ]
}
```

When a player enables the parent, all blocks matching `enchantedtree-*` get markers. When they enable a specific sub-entry instead, only that subset is matched.

**Nesting is one level deep.** Sub-entries cannot have their own `ExpandableEntries` — any nested entries will be stripped.

## Categories

There are four categories, each mapping to a GUI tab:

| Category | GUI Tab | Description |
|----------|---------|-------------|
| `Flora` | Flora | Plants, crops, mushrooms, trees |
| `Surface Ore` | Ore | Loose ore on the surface |
| `Deep Ore` | Ore | Ore found underground |
| `Other` | Other | Everything else (traders, clay, translocators) |

Surface Ore and Deep Ore appear as subgroups with headings within the Ore tab.

Category values are case-insensitive, so `"flora"`, `"Flora"`, and `"FLORA"` all work. Only these four values are accepted.

## Asset Path Patterns

### How Matching Works

`AssetPaths` patterns are matched against a block or entity's `Code.Path` property. This is the block code without the domain prefix. For example, the full block code `game:fruittree-branch-cherry-plain-fruit-ripe` has a `Code.Path` of `fruittree-branch-cherry-plain-fruit-ripe`.

The `*` wildcard matches zero or more characters:

| Pattern | Matches | Does Not Match |
|---------|---------|----------------|
| `fruittree-*` | `fruittree-branch-cherry-plain-fruit-ripe` | `fruit-blueberry` |
| `ore-*-malachite-*` | `ore-chalk-malachite-poor` | `looseores-malachite-chalk` |
| `trader-*-artisan-*` | `trader-north-artisan-1` | `artisan-trader` |
| `mushroom-*` | `mushroom-bolete-normal-1` | `mushrooms-recipe` |

### ExcludePaths

Use `ExcludePaths` to filter out blocks that match `AssetPaths` but shouldn't get markers:

```json
{
  "Label": "mymod:wild-plants",
  "AssetPaths": ["wildplant-*"],
  "ExcludePaths": ["wildplant-dead-*", "wildplant-dry-*"],
  "Defaults": {
    "Enabled": false,
    "Title": "mymod:wild-plants",
    "Icon": "grain",
    "Color": "green",
    "Pinned": false,
    "CoverageRadius": 9
  }
}
```

A block is excluded if it matches any pattern in `ExcludePaths`, even if it also matches `AssetPaths`.

### Finding Block Codes

To find block codes for the blocks you want to match:

1. In-game, enable the debug overlay (`.edi`) to see extended block information
2. Browse the game's block JSON files in `assets/game/blocktypes/`
3. Check entity codes in `assets/game/entities/`

## Requiring Other Mods

A definition file can describe markers for blocks or entities that only exist when some other mod is installed. Use `RequiresAllMods` and/or `RequiresAnyMod` so those markers only appear when that mod is actually loaded. When the requirement isn't met, the affected definitions are skipped as if they weren't in the file, and a line is written to the log.

| Field | Meaning |
|-------|---------|
| `RequiresAllMods` | Every listed mod ID must be loaded. |
| `RequiresAnyMod` | At least one listed mod ID must be loaded. Useful when the same content is available from alternative mods (for example, an original mod and a continued/forked version with a different mod ID). |

Both fields can be used together: then every mod in `RequiresAllMods` must be loaded **and** at least one mod in `RequiresAnyMod`. Leaving a field out (or giving an empty list) means no requirement.

The fields can be set at three levels, and every level that sets them must be satisfied:

- **Category object** — applies to everything in it (`Entries` and `Patches`). Since a compatibility file is usually written for one specific mod, this is the easiest way to make a whole file depend on that mod: set it once on each category object in the file.
- **Entry** — a top-level entry or a sub-entry in `ExpandableEntries`.
- **Patch** — the whole patch, or a single sub-entry added by `AddExpandableEntries`. See [Patching Definitions](Auto-Map-Markers-‐-Patching-Definitions).

Example compatibility file for a hypothetical mod with the ID `rockspack`:

```json
[
  {
    "Category": "Surface Ore",
    "RequiresAllMods": ["rockspack"],
    "Entries": [
      {
        "Label": "rockspack:loose-bauxite",
        "AssetPaths": ["looseores-bauxite-*"],
        "Defaults": {
          "Enabled": true,
          "Title": "rockspack:loose-bauxite",
          "Icon": "pick",
          "Color": "indianred",
          "Pinned": false,
          "CoverageRadius": 9
        }
      }
    ]
  },
  {
    "Category": "Flora",
    "RequiresAnyMod": ["rockspack", "rockspackcontinued"],
    "Patches": [
      {
        "TargetLabel": "egocarib-mapmarkers:flowers",
        "AddAssetPaths": ["rockspack-cliffflower-*"]
      }
    ]
  }
]
```

### Finding a Mod ID

A mod ID is not always the same as the mod's display name. To find it:

1. **From the game log (easiest).** Start the game (or join a world) with the mod installed, then open `client-main.log` in the [Logs folder](https://wiki.vintagestory.at/VintagestoryData_folder). Near the top is a line listing every loaded mod by ID:
   ```
   [Notification] Mods, sorted by dependency: game, egocaribautomapmarkers, creative, survival
   ```
2. **From the mod's files.** Open the mod's `.zip` (or folder) in your `Mods` folder and look at `modinfo.json`. The ID is the `modid` value:
   ```json
   "modid": "egocaribautomapmarkers",
   ```

Write the ID exactly as it appears there (mod IDs are lowercase). The base game's content counts as mods too: `game`, `survival` and `creative`.

## Mount-Triggered Markers

By default, marker entries are evaluated when a player interacts with a block or a trader. A second trigger mechanism exists for mountable entities: setting `"TriggerType": "Mount"` on an entry routes it to the mount/dismount detection registry instead. With this setting, a marker is created on dismounting the entity, and deleted upon mounting it. Note that the deletion logic requires the mount to still be within the coverage radius defined in the marker definition. If the mount moves far away from the marker, it won't be deleted when the player re-mounts the entity. Keep this limitation in mind when deciding if a marker makes sense.

The pattern syntax (`AssetPaths`, `*` wildcards, exact matches) is identical between trigger modes — only *when* the match is evaluated changes. The built-in Raft and Sailboat entries in `_core.json` are ordinary entries with `"TriggerType": "Mount"` and `AssetPaths` like `boat-raft-*` / `boat-sailed-*`.

### Adding a new mount entry

If your mod adds a boat-like entity that should have its own entry in the Other tab and its own marker settings, add a standalone entry with `"TriggerType": "Mount"`:

```json
[
  {
    "Category": "Other",
    "Entries": [
      {
        "Label": "mymod:canoe-marker",
        "AssetPaths": ["mycanoe-*"],
        "TriggerType": "Mount",
        "Defaults": {
          "Enabled": true,
          "Title": "mymod:canoe-marker",
          "Icon": "star1",
          "Color": "saddlebrown",
          "Pinned": true,
          "CoverageRadius": 24
        }
      }
    ]
  }
]
```

`AssetPaths` is matched against the entity's `Code.Path` on mount/dismount — the pattern `mycanoe-*` covers `mycanoe-aged`, `mycanoe-oak`, `mycanoe-birch`, etc.

### Non-boat mountables

The mount-trigger code is patched into `EntityAgent.TryMount` / `TryUnmount`, which in theory should fire for any mountable entity — not only boats. Non-boat mountables such as pack animals or mountable creatures from other mods *should* work with `TriggerType: "Mount"`, but only boats have been tested. Mod authors using this on non-boat entities are encouraged to verify behavior and report any issues.

## Labels and Localization

The `Label` field serves two purposes: it uniquely identifies the entry (no two entries should share a label), and it's used to resolve the entry's display name in the GUI. If a label is used more than once (in any category, including sub-entries), only the first is kept — built-in labels always win — and each repeat is skipped with a line in the log.

### Lang Key Resolution

Labels are resolved as language keys using the Vintage Story localization system:

- **`game:some-key`** — resolves against the base game's lang files. The `game:` prefix is stripped and `some-key` is looked up. If the key contains `*`, `Lang.GetMatching` is used to find a match.
- **`mymod:some-key`** — resolves against your mod's lang files. Provide translations in `assets/mymod/lang/en.json` (and other languages).
- **`egocarib-mapmarkers:some-key`** — resolves against Auto Map Markers' lang files.
- **Plain text** (no `:` separator) — used as-is with no localization. For example, `"Label": "My Custom Marker"` displays literally as "My Custom Marker".

### Lang File Example

In your mod's `assets/mymod/lang/en.json`:

```json
{
  "mymod:crystal-lamp": "Crystal Lamp",
  "mymod:enchanted-trees": "Enchanted Trees",
  "mymod:enchanted-tree-oak": "Enchanted Oak",
  "mymod:enchanted-tree-willow": "Enchanted Willow"
}
```

### DynamicTitle

When `DynamicTitle` is `true`, map markers will include the matched block/entity's localized name in parentheses after the defined marker Title. This is useful for entries that match many different blocks — for example, a "Berries" entry with `DynamicTitle` will create waypoints titled "Berries (Blueberry)", "Berries (Cranberry)", etc. based on what was actually found.

## Icons and Colors

### Icons

The `Icon` field accepts any icon name from the game's `textures/icons/worldmap/` assets. These are the same icons available in the vanilla waypoint dialog. Some commonly used icons include:

`circle`, `star1`, `star2`, `pick`, `ladder`, `tree`, `mushroom`, `grain`, `bee`, `trader`, `vessel`, `rocks`, `spiral`, `home`

### Colors

The `Color` field accepts:

- **CSS/X11 named colors** — `red`, `darkorange`, `mediumpurple`, `forestgreen`, `gold`, `cyan`, etc.
- **Hex codes** — `#FF5500`, `#3C1E05`, etc. (use the `#RRGGBB` format)

> **Note:** Players can change icons and colors in the GUI regardless of what you set as defaults.

## Complete Example

Here is a complete addon definition file for a hypothetical "Magic Mod":

```json
[
  {
    "Category": "Other",
    "Entries": [
      {
        "Label": "mymod:mana-crystal",
        "AssetPaths": ["manacrystal-*"],
        "ExcludePaths": ["manacrystal-depleted-*"],
        "Defaults": {
          "Enabled": true,
          "Title": "mymod:mana-crystal",
          "Icon": "star2",
          "Color": "cyan",
          "Pinned": false,
          "CoverageRadius": 5
        }
      }
    ]
  },
  {
    "Category": "Flora",
    "Entries": [
      {
        "Label": "mymod:magical-herbs",
        "AssetPaths": ["magicherb-*"],
        "DynamicTitle": true,
        "Defaults": {
          "Enabled": false,
          "Title": "mymod:magical-herbs",
          "Icon": "grain",
          "Color": "mediumpurple",
          "Pinned": false,
          "CoverageRadius": 9
        },
        "ExpandableEntries": [
          {
            "Label": "mymod:herb-moonpetal",
            "AssetPaths": ["magicherb-moonpetal-*"],
            "Defaults": {
              "Enabled": false,
              "Title": "mymod:herb-moonpetal",
              "Icon": "grain",
              "Color": "silver",
              "Pinned": false,
              "CoverageRadius": 9
            }
          },
          {
            "Label": "mymod:herb-sunbloom",
            "AssetPaths": ["magicherb-sunbloom-*"],
            "Defaults": {
              "Enabled": false,
              "Title": "mymod:herb-sunbloom",
              "Icon": "grain",
              "Color": "gold",
              "Pinned": false,
              "CoverageRadius": 9
            }
          }
        ]
      }
    ]
  }
]
```

## See Also

- [Patching Definitions](Auto-Map-Markers-‐-Patching-Definitions) — modify existing entries instead of creating new ones
- [Core Protection](Auto-Map-Markers-‐-Core-Protection) — rules that prevent conflicts with built-in markers
