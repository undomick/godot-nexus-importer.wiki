# Exporting

### Quick Export
The big button **"EXPORT SELECTED NOW"** performs the export for your current selection.

**Export Scope:**
*   **Active:** Exports only the currently selected collection.
*   **Children:** Exports the selected collection and any nested collections inside it.
*   **All:** Exports every collection in the file that has an "Export Type" set.

**Export Mode:**
*   **Geo & Mat:** The standard mode. Exports geometry and updates material files.
*   **Mat Only:** Updates `.tres` files only (fast if you just tweaked colors).
*   **Geo Only:** Updates the mesh only.

### What happens during export?
1.  **Validation:** Checks if paths are set.
2.  **Snapshot:** Temporarily applies modifiers, scales, and origin points (without modifying your actual Blender scene).
3.  **GLTF Generation:** Writes the standard file.
4.  **Post-Processing:** Moves textures to the correct target folder and handles UDIMs.
5.  **Optimization:** Runs `gltfpack` (if enabled).
6.  **Indexing:** Updates the internal `asset_index.json` so Nexus remembers where this file went.