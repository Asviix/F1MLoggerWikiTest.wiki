# Troubleshooting

This guide will help you resolve common issues encountered while using the F1Manager2024Logger plugin.

## Common Issues

### 1. Plugin Not Detected in SimHub
- **Cause:** The `.dll` file was not placed in the correct directory.
- **Solution:** Ensure the plugin `.dll` file is in the root directory of SimHub (e.g., `C:\Program Files\SimHub`).

### 2. Cheat Engine Table Not Working
- **Cause:** The `.CT` file is not running or the game process is not selected.
- **Solution:** 
  1. Open the `.CT` file in Cheat Engine.
  2. Attach it to the `F1Manager24.exe` process.
  3. Ensure the memory-mapped file is being created successfully.

### 3. Data Not Updating in SimHub
- **Cause:** The shared memory file is not being read.
- **Solution:** 
  1. Verify the path to the `F1Manager_Telemetry` file in the plugin settings.
  2. Ensure the `.CT` file is running and actively updating the shared memory.

### 4. CSV Exporter Not Working
- **Cause:** The exporter is not enabled, or the path is incorrect.
- **Solution:** 
  1. Enable the exporter in the plugin settings.
  2. Set a valid path for the CSV files in the settings.

### 5. Drivers' Data Missing
- **Cause:** Drivers are not selected in the plugin settings.
- **Solution:** Select the drivers to track in the **Tracked Drivers** section and save the selection.

---

If your issue persists, please refer to the [[FAQ]] or contact support for further assistance.
