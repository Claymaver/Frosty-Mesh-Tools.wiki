# Tools Tab

The Tools tab contains mesh preparation utilities, primarily for Frostbite coordinate fixes.

---

## Transform Prep (Frostbite)

Frostbite uses a different coordinate system than Blender. These tools fix that.

### Full Transform Prep

**One-click solution** for rigged meshes.

1. Select all meshes and the armature
2. Click **Full Transform Prep**

**What it does:**
1. Clear parents (keep transforms)
2. Apply all transforms to meshes
3. Apply all transforms to armature
4. Rotate everything -90° on X axis
5. Apply transforms
6. Rotate +90° on X axis
7. Re-parent meshes to armature

After this, your mesh will look correct in Blender AND have proper transforms for Frostbite.

---

### Check Transforms

Validates your mesh transforms:

- ✓ Scale is (1, 1, 1)
- ✓ X rotation is ~90° or 0°

Issues are printed to the console.

---

### Apply All Transforms

Quick button to apply location, rotation, and scale to selected objects.

Equivalent to: `Ctrl+A` → Apply All Transforms

---

## Mesh Tools

### Rename LOD0 Back

Removes the `:lod0` suffix from LOD0 meshes.

Useful if you want to restore original mesh names after testing.

**Before:** `M_body:lod0`  
**After:** `M_body`

---

## When to Use Transform Prep

**Use it when:**
- Importing rigged meshes from game files
- Your mesh appears sideways or rotated in-game
- You get transform-related errors

**Don't use it when:**
- Mesh is already properly oriented
- Working with simple props (usually not needed)

---

## Troubleshooting

If your mesh is still wrong after transform prep:

1. Check that armature was included in selection
2. Try running **Check Transforms** to identify issues
3. See [[Troubleshooting]] for more help

---

→ Back to [[Home]]
