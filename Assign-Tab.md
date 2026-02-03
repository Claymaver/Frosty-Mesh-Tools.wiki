# Assign Tab

The Assign tab is where you connect your meshes to the template's material slots.

---

## Material Slots List

Shows all materials found in the template:

| Column | Description |
|--------|-------------|
| ☑️ | Enable/disable this slot |
| Name | Material name from template |
| LODs | LOD range (e.g., "L0-5") |
| Polys | Polygon count of assigned mesh |
| ✓ | Assignment status |

---

## Assigning Meshes

### Method 1: Assign Selected
1. Click on a slot in the list
2. Select a mesh in the 3D viewport
3. Click **Assign Selected**

### Method 2: Object Picker
1. Click on a slot in the list
2. Click the object picker field
3. Select from the dropdown or use the eyedropper

---

## Clearing Assignments

Click the **X** button next to "Assign Selected" to clear the current slot.

---

## Disabling Slots

Uncheck the checkbox next to a slot to exclude it from LOD generation.

Useful when:
- You only want to replace certain parts
- Some materials don't need LODs
- Template has unused materials

---

## Assignment Status

The bottom shows: `Assigned: X / Y`

- **Green ✓** - All slots assigned
- **Red ⚠** - Some slots missing

You can still generate with unassigned slots - they'll be skipped.

---

## Polygon Counts

When a mesh is assigned, the list shows its polygon count. This helps you:
- Verify you assigned the right mesh
- Estimate final LOD sizes

---

→ Next: [[Generate-Tab]]
