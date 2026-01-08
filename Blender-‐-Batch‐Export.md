# Batch Export

The Batch Export panel allows you to process an entire folder structure of `.blend` files.

1.  **Root Directory:** Select the folder you want to scan (e.g., your `src/characters` folder).
2.  **Scan Directory:** Nexus lists all `.blend` files found recursively.
3.  **Select:** Choose which files to process using the checkboxes.
4.  **Batch Scope:**
    *   **Smart:** Checks the file hash. If the `.blend` file hasn't changed since the last export, it skips it.
    *   **Strictly:** Forces a re-export of everything.
5.  **Start Batch Export:**
    *   Nexus launches a background process.
    *   **Blender remains responsive.** You can continue working while the batch runs.
    *   A progress bar shows the status.
    *   Errors are logged to `nexus_batch_log.txt` in your project root.