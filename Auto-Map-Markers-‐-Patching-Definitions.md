# Patching Definitions

Patches let you modify existing marker entries without replacing them. Use patches when you want to add new asset paths or sub-entries to entries defined by Auto Map Markers' core file or by other mods.

## When to Use Patches vs. New Entries

| Goal | Approach |
|------|----------|
| Mark entirely new blocks/entities | Add a new entry in `Entries` |
| Add more block patterns to an existing entry | Use a patch with `AddAssetPaths` |
| Add sub-entries to an existing expandable entry | Use a patch with `AddExpandableEntries` |
| Make a non-expandable entry expandable | Use a patch with `AddExpandableEntries` |

## Patch Format

Patches are defined in the `Patches` array within a category object, alongside (or instead of) `Entries`:

```json
[
  {
    "Category": "Flora",
    "Patches": [
      {
        "TargetLabel": "egocarib-mapmarkers:flowers",
        "AddAssetPaths": ["mymod-magicflower-*"],
        "AddExpandableEntries": [
          {
            "Label": "mymod:magic-rose",
            "AssetPaths": ["mymod-magicflower-rose-*"],
            "Defaults": {
              "Enabled": false,
              "Title": "mymod:magic-rose",
              "Icon": "grain",
              "Color": "deeppink",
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

### MarkerPatchDef Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `TargetLabel` | string | yes | Label of the entry to patch. Searches both top-level entries and sub-entries within the specified category. |
| `AddAssetPaths` | array of string | no | Asset path patterns to add to the target's `AssetPaths`. Duplicates are skipped. |
| `AddExpandableEntries` | array of [MarkerEntryDef](Auto-Map-Markers-‐-Addon-Definitions#markerentrydef) | no | Sub-entries to add to the target. Only works on top-level entries. Each sub-entry can have its own `RequiresAllMods` / `RequiresAnyMod`. |
| `RequiresAllMods` | array of string | no | Mod IDs that must **all** be loaded, or the whole patch is skipped. See [Requiring Other Mods](Auto-Map-Markers-‐-Addon-Definitions#requiring-other-mods). |
| `RequiresAnyMod` | array of string | no | Mod IDs of which **at least one** must be loaded, or the whole patch is skipped. See [Requiring Other Mods](Auto-Map-Markers-‐-Addon-Definitions#requiring-other-mods). |

## How Target Resolution Works

The `TargetLabel` value is matched against entry labels within the category specified by `Category`:

1. Top-level entries are searched first
2. Sub-entries (inside `ExpandableEntries`) are searched next
3. The first match wins (labels are unique within a category)

For example, with `"Category": "Flora"` and `"TargetLabel": "game:block-flower-catmint-*"`, the patch targets the Catmint sub-entry inside the Flowers expandable entry.

## Features and Restrictions

- **Additive only.** Patches can only add — they cannot remove, replace, or modify existing fields. You cannot change an entry's defaults, remove asset paths, or delete sub-entries via patches.
- **Label must match.** If the target label is not found in the specified category, the patch is skipped and a warning is logged.
- **No duplicates.** If you try to add a sub-entry with a label that already exists in the target's `ExpandableEntries`, it is skipped.
- **No nesting.** You cannot add sub-entries to a sub-entry. If the target is itself a sub-entry (found inside another entry's `ExpandableEntries`), any `AddExpandableEntries` in the patch will be rejected. However, you can still use `AddAssetPaths` to expand the scope of existing sub-entries.
- **You can make an option expandable.** If you patch `AddExpandableEntries` onto an entry that has no expandable entries, it automatically becomes expandable. The entry gains an expand/collapse toggle in the GUI.

## Examples

### Adding Asset Paths to an Existing Entry

Add your mod's flower blocks to the built-in Flowers entry, so they get marked when the player has Flowers enabled:

```json
[
  {
    "Category": "Flora",
    "Patches": [
      {
        "TargetLabel": "egocarib-mapmarkers:flowers",
        "AddAssetPaths": ["mymod-enchantedflower-*", "mymod-glowpetal-*"]
      }
    ]
  }
]
```

### Adding Sub-Entries to an Expandable Entry

Add a new trader type to the built-in Traders expandable entry:

```json
[
  {
    "Category": "Other",
    "Patches": [
      {
        "TargetLabel": "egocarib-mapmarkers:traders",
        "AddExpandableEntries": [
          {
            "Label": "mymod:trader-blacksmith",
            "AssetPaths": ["trader-*-blacksmith-*"],
            "Defaults": {
              "Enabled": true,
              "Title": "mymod:trader-blacksmith",
              "Icon": "trader",
              "Color": "orange",
              "Pinned": false,
              "CoverageRadius": 20
            }
          }
        ]
      }
    ]
  }
]
```

### Making a Non-Expandable Entry Expandable

The built-in Reeds entry is not expandable by default. You can make it expandable by adding sub-entries:

```json
[
  {
    "Category": "Flora",
    "Patches": [
      {
        "TargetLabel": "egocarib-mapmarkers:reeds",
        "AddExpandableEntries": [
          {
            "Label": "mymod:coopers-reed",
            "AssetPaths": ["tallplant-coopersreed-*"],
            "Defaults": {
              "Enabled": false,
              "Title": "mymod:coopers-reed",
              "Icon": "grain",
              "Color": "darkkhaki",
              "Pinned": false,
              "CoverageRadius": 20
            }
          },
          {
            "Label": "mymod:papyrus",
            "AssetPaths": ["tallplant-papyrus-*"],
            "Defaults": {
              "Enabled": false,
              "Title": "mymod:papyrus",
              "Icon": "grain",
              "Color": "olive",
              "Pinned": false,
              "CoverageRadius": 20
            }
          }
        ]
      }
    ]
  }
]
```

### Patching a Sub-Entry's Asset Paths

Add asset paths to a specific sub-entry (like adding more flower variants to Catmint):

```json
[
  {
    "Category": "Flora",
    "Patches": [
      {
        "TargetLabel": "game:block-flower-catmint-*",
        "AddAssetPaths": ["mymod-wildcatmint-*"]
      }
    ]
  }
]
```

## Error Handling

All patch errors and warnings are logged to the Vintage Story client log. To check for issues, review `client-main.log` in the game's [Logs folder](https://wiki.vintagestory.at/VintagestoryData_folder). Successful patches are logged as informational messages; failures are logged as warnings.

### Possible issues:

| Log Message | Cause | Fix |
|-------------|-------|-----|
| `has no Target — skipped` | Missing `TargetLabel` field | Add a `TargetLabel` with the label of the entry to patch |
| `targets category '...' which doesn't exist` | Wrong category string | Use the correct category identifier |
| `targets '...' which was not found` | Target label doesn't exist | Check the label spelling against `_core.json` or the addon that defines it |
| `cannot add expandable entries to sub-entry` | Trying to nest sub-entries | Only top-level entries can have sub-entries |
| `sub-entry '...' already exists` | Duplicate sub-entry label | Remove the duplicate or use a different label |
| `skipped - required mods not loaded` | A `RequiresAllMods` / `RequiresAnyMod` requirement isn't met (informational) | Expected when the other mod isn't installed. If it is installed, check the mod ID — see [Finding a Mod ID](Auto-Map-Markers-‐-Addon-Definitions#finding-a-mod-id) |

## See Also

- [Addon Definitions Guide](Auto-Map-Markers-‐-Addon-Definitions) — creating new marker entries from scratch
- [Core Protection](Auto-Map-Markers-‐-Core-Protection) — rules for built-in markers
