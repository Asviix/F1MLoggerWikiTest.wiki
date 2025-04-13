# Settings

This page explains the settings available in the `F1Manager2024PluginSettings.cs` file and their functionality. These settings allow you to customize the behavior of the F1 Manager 2024 Plugin.

## Available Settings

### `Path`
- **Type:** `string`
- **Default Value:** `null`
- **Description:** Specifies the file path used by the plugin. Customize this to point to a specific directory or file required by the plugin.

### `ExporterEnabled`
- **Type:** `bool`
- **Default Value:** `false`
- **Description:** Enables or disables the exporter functionality. Set to `true` to activate the exporter or `false` to deactivate it.

### `ExporterPath`
- **Type:** `string`
- **Default Value:** `null`
- **Description:** Specifies the file path where the exporter will save its output. This should be set if `ExporterEnabled` is `true`.

### `trackedDrivers`
- **Type:** `string[]`
- **Default Value:** `["MyTeam1", "MyTeam2"]`
- **Description:** Defines the list of drivers to be tracked by the plugin. Customize this array to include the names of drivers you want to monitor.

---
