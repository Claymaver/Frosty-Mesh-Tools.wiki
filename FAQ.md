# Frequently Asked Questions

## General

### What games does this work with?
Any Frostbite engine game that FrostMeshy supports, primarily Star Wars Battlefront II, but potentially others like Battlefield, FIFA, etc.

### Do I still need FrostMeshy?
Yes, currently. Frosty Mesh Tools handles the Blender side (LOD generation, transforms, export). FrostMeshy handles the conversion to Frostbite format.

### Can I use this for props/vehicles, not just characters?
Yes! The workflow is the same. You may not need Transform Prep for simple props.

---

## Technical

### What's the difference between mesh.res and blocks.res?
- `*_mesh.res` - Contains material/LOD structure info (what we parse)
- `blocks.res` - Contains other mesh data (don't use this as template)

### Why is the export scale 0.01?
Frostbite games use a different unit scale. 1 Blender unit ≈ 100 game units, so we scale down by 0.01.

### What decimation method should I use?
- **Collapse** - Best for most meshes (organic, characters)
- **Un-Subdivide** - If mesh was subdivision modeled
- **Planar** - Hard surface models with flat areas

---

## Workflow

### Can I generate LODs for multiple characters at once?
Currently, you work with one template at a time. Generate and export, then load a new template.

### Do I need to assign all material slots?
No. Disable or skip slots you don't need. Only assigned+enabled slots generate LODs.

### Can I edit LODs after generating?
Yes! The decimation is non-destructive (live modifiers) until you click "Apply All".

---

## Troubleshooting

### Why does my mesh look correct in Blender but wrong in-game?
Run **Full Transform Prep** before generating LODs. This fixes the coordinate system difference.

### Why are some LODs missing polygons/broken?
Try a less aggressive preset, or use a different decimation method. Some meshes don't decimate well.

### The addon doesn't see my template files
Check that:
1. Files are `*_mesh.res` (not `blocks.res`)
2. Folder structure is `Samples/Subfolder/file_mesh.res`
3. Click Refresh after adding new files
