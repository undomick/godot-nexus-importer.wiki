# Collection Settings

In Nexus, a **Collection** usually represents one Asset (e.g., a "Chair", a "Character", or a "Room").

Select a Collection in the Outliner to see these settings.

### Export Type
Defines what this collection represents:
*   **None (Exclude):** This collection is ignored.
*   **Asset:** A standard prop (e.g., Furniture, Weapon). Exported as a `.gltf` scene.
*   **Skeletal Asset:** A character or animated object with an Armature.
*   **Animation Library:** Contains animations only (targeting another asset).
*   **Level:** A full environment scene.
*   **MultiMesh:** A special mode for scattered foliage/debris (see *Object Settings*).

### Root Type
Determines the root node class in Godot:
*   **Node3D:** Basic container.
*   **StaticBody3D:** For non-moving objects (walls, rocks).
*   **RigidBody3D:** For physics objects that move/fall.
*   **CharacterBody3D:** For players/NPCs.
*   **Area3D:** For trigger zones.
*   **NavigationRegion3D:** For navmeshes.

### Metadata & Logic
*   **Script:** Link a `.gd` or `.cs` script. It will be automatically attached to the root node in Godot.
*   **Godot Group:** Add the object to a specific group (e.g., "Interactables") for easy access in your code.

### Physics
*   **Physics Material:** Link a `.phymat` file for friction/bounce.
*   **Surface Tag:** A custom string (e.g., "Wood", "Metal") stored in metadata. Useful for footprint sound systems.
*   **Layers & Masks:** A visual grid to set collision bits (1-32). Matches Godot's layer system.

### Asset Library
*   **Add to Asset Library:** If checked, Nexus automatically registers this collection in Blender's internal Asset Browser and generates a thumbnail.