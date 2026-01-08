# Advanced Options

### Optimizer (gltfpack)
Nexus bundles `gltfpack`, a powerful tool that optimizes 3D files.
*   **Use Optimizer:** When enabled, your `.gltf` files are compressed and simplified after export. This drastically reduces file size and load times in Godot.

### Light Baking
*   **Auto-Configure:**
    *   If you export a **Level/StaticBody**, Nexus sets the global illumination mode to **Static** (Lightmaps).
    *   If you export a **Character/RigidBody**, it sets it to **Disabled/Dynamic**.

### Animation Markers
If you place Markers in the Blender Timeline (press `M`), Nexus exports them as Godot Animation Events (Method Call Tracks).
*   *Requirement:* In Godot, your script must have a function `on_nexus_event(event_name)`.

### Folder Organization
You can customize how files are stored in the Target folder:
*   **Use Master Folder:** Puts everything into a `game/assets` or `game/props` folder.
*   **Sort by Type:** Automatically creates subfolders like `.../assets/` or `.../levels/`.
*   **Create Asset Folder:** Creates a dedicated folder for each asset (e.g., `game/assets/Chair/Chair.gltf` and `Chair.tres`). Recommended to keep textures and materials together.
