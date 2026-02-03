# Quick Start Guide

This guide walks you through the complete workflow from start to finish.

---

## Overview

```
Frosty Editor          Blender                    Back to Frosty
     ↓                    ↓                            ↓
Export mesh.res  →  Prep & Generate LODs  →  Convert & Import
```

---

## Step 1: Export Template from Frosty Editor

1. Open Frosty Editor with your game
2. Find the mesh asset you want to replace
3. Right-click → **Export**
4. Save to an organized folder structure:

```
Samples/
├── DarthVader/
│   └── darthvader_01_mesh.res
├── Stormtrooper/
│   └── stormtrooper_mesh.res
```

> ⚠️ Export the `*_mesh.res` file, **not** `blocks.res`

---

## Step 2: Prepare Your Mesh

1. Import or create your replacement mesh in Blender
2. Set up materials as needed
3. If rigged, ensure the armature is properly configured

---

## Step 3: Fix Transforms (Rigged Meshes)

If your mesh has an armature:

1. Select all meshes and the armature
2. Go to **Tools** tab
3. Click **Full Transform Prep**

This fixes the coordinate system for Frostbite.

---

## Step 4: Load Template

1. Go to **Template** tab
2. Set your **Samples Folder** path
3. Select your template from the dropdown

Or click **Browse...** to manually select a mesh.res file.

---

## Step 5: Assign Meshes

1. Go to **Assign** tab
2. Select a material slot from the list
3. Select your mesh in the 3D viewport
4. Click **Assign Selected**
5. Repeat for each slot you need
6. Disable unused slots with the checkbox

---

## Step 6: Generate LODs

1. Go to **Generate** tab
2. Choose a preset (High Quality recommended)
3. Click **Generate LODs**

Your source mesh becomes LOD0, and LOD1-5 are created with decimation.

---

## Step 7: Export FBX

1. Go to **Export** tab
2. Set your export **Path** and **Name**
3. Keep **Scale** at **0.01**
4. Click **Export FBX**

---

## Step 8: Convert & Import

Use FrostMeshy to convert the FBX to Frostbite format, then import back into Frosty Editor.

---

## Next Steps

- [[Template-Tab]] - Detailed template options
- [[Generate-Tab]] - Fine-tuning LOD generation
- [[Troubleshooting]] - Common issues
