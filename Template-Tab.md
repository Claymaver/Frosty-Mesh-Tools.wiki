# Template Tab

The Template tab is where you load mesh.res files exported from Frosty Editor.

---

## Samples Folder

Set the path to your folder containing template subfolders.

**Expected structure:**
```
Samples/
├── CharacterA/
│   └── charactera_mesh.res
├── CharacterB/
│   └── characterb_mesh.res
└── Vehicle/
    └── vehicle_mesh.res
```

Each subfolder should contain the `*_mesh.res` file (not `blocks.res`).

---

## Template Dropdown

Once you set a samples folder, the dropdown populates with available templates.

- Select a template to load it automatically
- Click the **🔄 Refresh** button to rescan the folder

---

## Manual Browse

Click **Browse...** to manually select a mesh.res file from anywhere on your system.

---

## Last Template

If enabled in [[Preferences]], a **Last** button appears to quickly reload your previous template.

---

## What Gets Loaded

When you load a template, the addon:

1. Parses the mesh.res file
2. Extracts material names
3. Determines LOD ranges for each material
4. Populates the material slots list

You'll see the results in the status bar at the top of the panel.

---

## Tips

- Always use `*_mesh.res`, never `blocks.res`
- Organize templates in subfolders for easier management
- The folder name becomes the template display name

---

→ Next: [[Assign-Tab]]
