# Project Path Setup

Before you can export anything, Nexus needs to know where your project lives. This ensures that textures and models are saved in the correct relative paths for Godot.

Open the **"Project Paths"** panel in the Nexus sidebar.

### The 3 Paths

1.  **Project Root:**
    *   This is the main folder that contains your entire repository.
    *   *Example:* `C:/Projects/MyRPG`

2.  **Source Folder:**
    *   The subfolder where you keep your `.blend` files, raw textures, and concept art. Nexus will look here for Batch Exports.
    *   *Default:* `src` (e.g., `C:/Projects/MyRPG/src`)

3.  **Target Folder:**
    *   The subfolder that contains your actual Godot project (where the `project.godot` file is located). This is where Nexus will export files to.
    *   *Default:* `game` (e.g., `C:/Projects/MyRPG/game`)

> **Note:** If these paths are not set, the Export buttons will be locked to prevent you from accidentally saving files to the wrong location.