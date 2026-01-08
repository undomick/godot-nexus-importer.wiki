# Material Settings

Nexus decouples Blender materials from Godot materials to allow safe renames and updates.

### The Nexus ID
Every material gets a unique `UUID`. This means you can rename "Material.001" to "RedPlastic" in Blender, and Nexus knows it is still the same material in Godot. It won't break your links.

### Material Modes
1.  **Generate New:** Nexus creates a `.tres` file (StandardMaterial3D) based on your Blender nodes.
2.  **Reference Existing:** Link a Blender material to an existing Godot `.tres` file. Nexus will not overwrite the file; it just ensures the model uses it.

### ORM Packer
Godot's `ORMMaterial3D` is more performant but requires Occlusion, Roughness, and Metallic to be packed into a single texture (Red, Green, Blue channels).
*   Click **"Pack Textures (ORM Tool)"**.
*   Select your 3 gray-scale images.
*   Nexus combines them, saves the file to your project, and updates your material node tree to use the new texture.

### Texture Ingest
If you use textures from your Desktop or Downloads folder, clicking **"Auto Ingest Textures"** will copy them into your project's `src/textures/ingested` folder and update the file paths. This ensures your project is portable.
