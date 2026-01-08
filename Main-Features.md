Nexus is packed with features designed to save you hours of manual work. Here is what it can do:

### 🏠 Project Management
*   **Split Workflow:** Keeps your raw Blender files (`src`) separate from your actual game files (`game`), automatically moving and organizing exports.
*   **Asset Indexing:** Nexus tracks every exported asset. If you rename a collection in Blender, Nexus updates the link, ensuring you don't end up with duplicate ghost files in Godot.

### 📦 Smart Exporting
*   **One-Click Export:** Export the active asset, its children, or the entire scene with a single button.
*   **Smart Cache:** Nexus knows if an asset hasn't changed. It won't waste time re-exporting objects that are already up to date.
*   **Batch Export:** Scan your entire project folder and export hundreds of `.blend` files in the background without freezing Blender.

### 🎮 Game-Ready Data
*   **Physics Automation:** Define collision shapes (Box, Sphere, Capsule, Trimesh) and physics layers/masks directly in Blender.
*   **LOD Management:** Simply name your objects with `_LOD1`, `_LOD2` suffixes. Nexus calculates distance ranges and sets up Godot's visibility ranges automatically.
*   **Godot Classes:** Choose if your asset should be a `Node3D`, `StaticBody3D`, `CharacterBody3D`, or even a `NavigationRegion3D` upon import.

### 🎨 Material Synchronization
*   **UUID Tracking:** Materials are tracked by ID. You can rename them in Blender without breaking the link to the Godot `.tres` file.
*   **ORM Packing:** Includes a tool to combine Occlusion, Roughness, and Metallic maps into a single optimized texture.
*   **Texture Ingest:** Automatically copies textures from your Downloads folder into your project structure.

### 🚀 Optimization
*   **gltfpack Integration:** Automatically compresses meshes using `meshoptimizer` algorithms for high-performance geometry.
*   **MultiMesh Support:** Uses Geometry Nodes to scatter instances (like grass), but exports them as high-performance `MultiMeshInstance3D` files for Godot.