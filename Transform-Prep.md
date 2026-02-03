# Transform Prep



---

## Why Transform Prep?

Blender and Frostbite use different coordinate systems:

| | Blender | Frostbite |
|---|---------|-----------|
| Up | Z | Y |
| Forward | -Y | Z |

Without transform prep, meshes appear rotated in-game.

---

## The -90°/+90° Trick

1. **Rotate -90° on X** - Aligns Blender Z-up to Frostbite Y-up
2. **Apply transforms** - Bakes rotation into mesh data
3. **Rotate +90° on X** - Restores visual appearance

**Result:** Looks correct in Blender AND has correct transforms for export.

---

## Full Transform Prep Steps

When you click **Full Transform Prep**:

```
1. Clear parents (keep transforms)
2. Apply transforms on meshes
3. Apply transforms on armature
4. Rotate all -90° on X
5. Apply transforms
6. Rotate all +90° on X
7. Re-parent meshes to armature
```

---

## When to Use

| ✅ Use | ❌ Don't Use |
|--------|-------------|
| Imported game meshes | Already oriented correctly |
| Rigged characters | Simple props |
| Mesh rotated in-game | Already ran it (don't run twice!) |

---


