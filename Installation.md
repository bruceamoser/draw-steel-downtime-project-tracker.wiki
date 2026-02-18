# Installation

## Method 1: Manifest URL (Recommended)

1. Open Foundry VTT and go to **Settings → Add-on Modules → Install Module**.
2. Paste the following manifest URL into the **Manifest URL** field at the bottom:

```
https://github.com/bruceamoser/draw-steel-downtime-project-tracker/releases/latest/download/module.json
```

3. Click **Install**.
4. Go to your world's **Settings → Manage Modules** and enable **Draw Steel: Project Point Tracker**.

This method automatically receives update notifications when new versions are released.

## Method 2: Manual Download

1. Go to the [Releases page](https://github.com/bruceamoser/draw-steel-downtime-project-tracker/releases).
2. Download the `.zip` file from the latest release.
3. Extract the contents into your Foundry VTT modules folder:
   - **Windows:** `%localappdata%/FoundryVTT/Data/modules/`
   - **macOS:** `~/Library/Application Support/FoundryVTT/Data/modules/`
   - **Linux:** `~/.local/share/FoundryVTT/Data/modules/`
4. The extracted folder should be named `ds-project-tracker`.
5. Restart Foundry VTT, then enable the module in **Settings → Manage Modules**.

## Updating

When a new version is available, Foundry will show an update notification in the module management screen. Click **Update** to install the latest version.

## Requirements

- **Foundry VTT** version 13 or newer
- **Draw Steel** system must be installed and active
- The module will not load if another game system is in use
