# Transform Prep

Understanding and using transform preparation for Frostbite exports.

---

## Why Transform Prep?

Frostbite uses a different coordinate system than Blender:

| | Blender | Frostbite |
|---|---------|-----------|
| Up | Z | Y |
| Forward | -Y | Z |

Without transform prep, your mesh will appear rotated or sideways in-game.

---

## The -90°/+90° Trick

The transform prep workflow:

1. **Rotate -90° on X** - Aligns Blender's Z-up to Frostbite's Y-up
2. **Apply transforms** - Bakes the rotation into the mesh data
3. **Rotate +90° on X** - Restores visual appearance in Blender

**Result:** Mesh looks correct in Blender AND has correct internal transforms for export.

---

## Full Transform Prep Steps

When you click **Full Transform Prep**, the addon:

```
1. Clear parents (keep transforms)
   └─ Meshes become independent while keeping position

2. Apply transforms on meshes
   └─ Bakes location/rotation/scale into mesh data

3. Apply transforms on armature
   └─ Bakes armature transforms

4. Rotate all -90° on X
   └─ Everything tilts forward

5. Apply transforms
   └─ Bakes the rotation

6. Rotate all +90° on X
   └─ Visual appearance restored

7. Re-parent meshes to armature
   └─ Restores rig relationship
```

---

## When to Use

### ✅ Use Transform Prep

- Imported meshes from game files
- Rigged characters
- Any mesh that appears rotated in-game

### ❌ Don't Use Transform Prep

- Meshes already exported from Frostbite workflow
- Simple props that work without it
- After already running transform prep (don't run twice!)

---

## Check Transforms

Use **Check Transforms** to validate:

**Good transforms:**
- Scale = (1, 1, 1)
- X Rotation ≈ 90° or 0°

**Bad transforms:**
- Non-uniform scale
- Unusual rotation values

---

## Manual Transform Prep

If you need to do it manually:

```python
# In Blender:
1. Select all meshes
2. Alt+P → Clear Parent (Keep Transform)
3. Ctrl+A → Apply All Transforms

4. Select all + armature
5. R → X → -90 → Enter
6. Ctrl+A → Apply All Transforms
7. R → X → 90 → Enter

8. Select meshes, then armature
9. Ctrl+P → Armature Deform
```

---

## Troubleshooting

### Mesh still wrong after transform prep

1. Make sure armature was included
2. Check you only ran it once
3. Verify with **Check Transforms**

### Can't undo transform prep

If you need to reset:
1. Reimport the original mesh
2. Or use Blender's undo history (Ctrl+Z repeatedly)

### Mesh detached from armature

Transform prep re-parents automatically. If it failed:
1. Select mesh, then armature
2. Ctrl+P → Armature Deform
