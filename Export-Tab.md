# Export Tab

The Export tab configures and executes the FBX export.

---

## Export Settings

### Path
The folder where the FBX will be saved.

- Use `//` for relative paths (next to .blend file)
- Or set an absolute path

### Name
The filename (without `.fbx` extension).

### Scale
Export scale factor.

| Scale | Use For |
|-------|---------|
| **0.01** | Frostbite games (default) |
| 1.0 | Standard FBX |

> ⚠️ **Always use 0.01** for Frostbite games. This is critical for correct in-game scale.

---

## Export Status

Shows what will be exported:

- Number of LOD meshes
- Whether modifiers will be applied on export

---

## Export FBX Button

Exports all LOD meshes and visible armatures to a single FBX file.

**Settings automatically applied:**
- Triangulated faces
- Tangent space enabled
- Mesh modifiers applied
- Deform bones only
- Y-up bone axis

---

## What Gets Exported

✅ **Included:**
- All meshes named `*:lod0` through `*:lod5`
- Armatures that are visible and connected to exported meshes

❌ **Not included:**
- Hidden objects
- Non-LOD meshes
- Hidden armatures

---

## After Export

The FBX is ready to be processed by your mesh converter tool.

---

→ Next: [[Tools-Tab]]
