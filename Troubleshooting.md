# Troubleshooting

Common issues and solutions.

---

## Template Loading Issues

### "No materials found" when loading template

**Causes:**
- Selected `blocks.res` instead of `*_mesh.res`
- Corrupted or non-standard mesh.res file
- File uses unusual material naming

**Solutions:**
1. Make sure you select the `*_mesh.res` file
2. Check the Blender console for parser output
3. Try a different template to test

---

### Template dropdown is empty

**Causes:**
- Samples folder path is incorrect
- Folder structure doesn't match expected format
- No valid mesh.res files in subfolders

**Solutions:**
1. Verify the samples folder path exists
2. Check folder structure:
   ```
   Samples/
   ├── SubfolderA/
   │   └── something_mesh.res
   ```
3. Click **Refresh** button

---

## Generation Issues

### "No meshes assigned" error

**Cause:** No source meshes are connected to material slots.

**Solution:** Go to Assign tab and assign at least one mesh.

---

### Decimation creates artifacts

**Causes:**
- Ratio too aggressive
- Wrong decimation method
- Non-manifold geometry

**Solutions:**
1. Use higher ratios (start with High Quality preset)
2. Try **Collapse** method (best for most meshes)
3. Enable **Symmetry** if model is symmetric
4. Fix mesh topology issues before generating

---

## Export Issues

### Wrong scale in-game

**Cause:** Export scale not set to 0.01

**Solution:** Set Export Scale to **0.01** (this is critical for Frostbite)

---

### Missing armature in export

**Causes:**
- Armature is hidden
- Armature not connected to mesh

**Solutions:**
1. Unhide the armature before export
2. Ensure mesh has Armature modifier pointing to the armature

---

## Transform Issues

### Model appears sideways/rotated in-game

**Cause:** Transforms not prepared for Frostbite coordinate system.

**Solution:** 
1. Select all meshes + armature
2. Go to **Tools** tab
3. Click **Full Transform Prep**

---

### Transform Prep doesn't fix the issue

**Causes:**
- Armature wasn't selected
- Already ran transform prep (running twice will break it)
- Non-standard rig setup

**Solutions:**
1. Ensure armature is selected along with meshes
2. If you ran it twice, undo and try once
3. Run **Check Transforms** to see current state

---

## Other Issues

### "ReferenceError: StructRNA of type Object has been removed"

**Cause:** A source mesh was deleted while still assigned to a slot.

**Solution:** 
1. Clear the affected slot
2. Re-assign a mesh
3. Or reload the template

---

### Panel doesn't appear

**Causes:**
- Addon not enabled
- Sidebar not visible

**Solutions:**
1. Check addon is enabled in Preferences
2. Press `N` in 3D viewport to show sidebar
3. Look for "Frosty Mesh" tab

---

## Getting Help

If your issue isn't listed:

1. Check the Blender **System Console** for error messages
   - Windows: **Window → Toggle System Console**
2. Note the exact steps that cause the issue
3. Open an issue on GitHub with:
   - Blender version
   - Addon version
   - Steps to reproduce
   - Error messages
