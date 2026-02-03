# Generate Tab

The Generate tab is where you configure and create your LOD meshes.

---

## Validation Panel

Before generating, the addon checks:

- ✓ Template loaded
- ✓ Meshes assigned
- ⚠ Warnings (unassigned slots, existing LODs)
- ✗ Errors (blocking issues)

The **Generate LODs** button is disabled if there are errors.

---

## Presets

Quick configurations for common use cases:

| Preset | LOD1 | LOD2 | LOD3 | LOD4 | LOD5 | Best For |
|--------|------|------|------|------|------|----------|
| **High Quality** | 50% | 40% | 30% | 20% | 10% | Characters, heroes |
| **Medium** | 50% | 38% | 26% | 14% | 2% | General use |
| **Aggressive** | 40% | 30% | 20% | 10% | 1% | Background objects |
| **Custom** | — | — | — | — | — | Your values |

See [[Decimation-Presets]] for detailed comparison.

---

## LOD1 Ratio

The decimation ratio for LOD1 (closest detail level after LOD0).

- `0.5` = 50% of original polygons
- Lower = fewer polygons

---

## Ratio Step

How much to reduce for each subsequent LOD.

- `0.1` = 10% less each level
- LOD2 = LOD1 - step
- LOD3 = LOD2 - step
- etc.

---

## Preview

Shows the calculated ratios and polygon counts (if LODs exist):

```
LOD0: 100% (10,000)
LOD1: 50%  (5,000)
LOD2: 40%  (4,000)
...
```

---

## Advanced Settings

Click the arrow to expand:

### Decimation Method
- **Collapse** - Best for most meshes (default)
- **Un-Subdivide** - Good for cleanly subdivided meshes
- **Planar** - Good for hard surface models

### Symmetry
Preserve symmetry on X, Y, or Z axis during decimation.

---

## Generate LODs Button

Creates all LOD meshes:

1. Renames your source mesh to `materialname:lod0`
2. Duplicates and creates LOD1-5 with decimate modifiers
3. Organizes into collections (if enabled)

---

## Live Modifier Controls

After generating, while modifiers are still live:

- **Update Ratios** - Apply new ratio values without regenerating
- **Apply All** - Permanently bake the decimation

---

## Utilities

### Select/Isolate LOD
Quick buttons to select or isolate specific LOD levels.

### Show All
Unhide all LOD meshes.

### Organize into Collections
Sort LODs into collections: `LODs/LOD0`, `LODs/LOD1`, etc.

### Remove Generated LODs
Delete LOD1-5 while keeping LOD0 (your source mesh).

---

→ Next: [[Export-Tab]]
