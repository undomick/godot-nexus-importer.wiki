# Object Settings

You can override settings for individual objects inside a collection. Select an object in the 3D Viewport to configure. Nexus adapts the settings panel based on the type of object you selected (Mesh, Light, Camera, or Curve).

### Mesh Operations (Geometry)
*   **Apply Scale:** Automatically applies scale (Ctrl+A) before export. Essential for correct physics.
*   **Preserve Origin:** If unchecked, the object's origin is centered to its geometry bounds.
*   **Discard Mesh:** Exports the node hierarchy (and physics) but removes the visual mesh. Useful for invisible collision barriers or logic nodes.

### Collision Shapes
Instead of complex mesh colliders, you can generate efficient primitives:
*   **Box / Sphere / Capsule / Cylinder:** Generates the corresponding Godot Shape3D based on the object's bounding box.
*   **Trimesh:** Generates a detailed `ConcavePolygonShape3D` (for static levels).
*   **Convex Hull:** Generates a simplified `ConvexPolygonShape3D` (for dynamic debris).

> **Note:** You can set a **Surface Tag Override** here if a specific part of your model (e.g., a glass window) needs a different sound than the rest of the object.

### LODs (Level of Detail)
Nexus uses a suffix-based system.
1.  Name your main object `MyProp`.
2.  Name lower-poly versions `MyProp_LOD1`, `MyProp_LOD2`.
3.  Nexus detects this hierarchy.
4.  **Settings:** On the base object, set **Max Distance** and **Fade Transition**. Nexus calculates the switching distances for all LODs automatically.

### Curves (Paths)
If you select a Curve object (Bezier or Poly), Nexus offers a special export mode.
*   **Export as Path3D:**
    *   **Enabled:** The curve is exported as a Godot `Path3D` node containing a `Curve3D` resource. This is perfect for enemy patrol routes, camera rails, or vehicle paths. It supports Tilt and Cyclic settings from Blender.
    *   **Disabled:** The curve is exported as standard mesh geometry (if it has bevel/extrude settings).

### Lights
Nexus converts Blender lights into their Godot equivalents (`OmniLight3D`, `SpotLight3D`, `DirectionalLight3D`).
*   **Standard Settings:** Color, Energy (Watts), and Radius are automatically converted.
*   **Shadow Mode (Omni Lights):**
    *   *Dual Paraboloid:* Faster, standard for games.
    *   *Cubemap:* Higher quality shadows, but more expensive.

### Cameras
Blender cameras are converted to `Camera3D` nodes.
*   **Attributes:** Field of View (FOV), Focal Length, and Clipping Planes are synchronized.
*   **Depth of Field:** If you enable "Depth of Field" in Blender and set a focus distance/object, these settings are carried over to Godot's camera attributes.

### Placeholders
If you have an Empty in your collection, you can enable **"Is Godot Placeholder"**. This object will be replaced by a specific Godot Scene (`.tscn`) during import.
*   *Use case:* Placing logic entities like "Enemy Spawners" or "Torches" in Blender that are fully scripted scenes in Godot.