# Project Maintenance

Over time, projects accumulate "garbage"—links to files that were deleted, or files in Godot that no longer have a Blender source.

### The Health Check
Click **"Validate Project Health"** to scan your project.

### Report Categories
*   **Orphans:** Your index says "Chair.gltf exists", but the file is missing on the hard drive.
    *   *Action:* **Cleanup Orphans** removes these bad entries from the database.
*   **Unindexed Files (Ghosts):** There is a "Table.gltf" in your Godot folder, but Nexus doesn't know about it (maybe you renamed the Blender file to "ModernTable").
    *   *Action:* **Delete Unindexed** deletes these files from the hard drive to save space.
    *   *Action:* **Register** allows you to manually add a file to the index if you want to keep it.