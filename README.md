# Mod Manager for Sunkenland

A simple in-game mod manager that lets you view installed mods and edit their configuration files without leaving the game.

## Features

- **View Installed Mods** - See all BepInEx mods currently loaded
- **Edit Configs** - Modify mod settings directly in-game
- **Save/Reload** - Save changes or reload configs from file
- **Main Menu Integration** - Adds a "Mods" button to the main menu

## Installation

1. Make sure you have [BepInEx 5.4.x](https://github.com/BepInEx/BepInEx/releases) installed for Sunkenland
2. Download `ModManager.dll`
3. Copy it to your `BepInEx/plugins/` folder:
   ```
   Sunkenland/
   └── BepInEx/
       └── plugins/
           └── ModManager.dll  <-- Put it here
   ```
4. Launch the game

## Usage

**Main Menu Only** - The Mod Manager is only accessible from the main menu, not during gameplay.

### Opening the Mod Manager

- Click the **"Mods"** button in the main menu (next to Settings)
- Or press **F9**

### Viewing Mods

1. Click on "Installed Mods" tab
2. Select a mod from the list on the left
3. View mod details on the right (GUID, version, config status)

### Editing Configs

1. Select a mod that has a config file (indicated by ⚙ icon)
2. Click "Edit Config" or switch to the "Config Editor" tab
3. Modify the values as needed
4. Click **"Save Changes"** to save (button turns orange when you have unsaved changes)
5. Click "Reload" to discard changes and reload from file

> **Note:** Some config changes may require a game restart to take effect.

## Requirements

- Sunkenland
- BepInEx 5.4.x

## Troubleshooting

**Mods button doesn't appear?**
- Press F9 to open the manager manually
- Check `BepInEx/LogOutput.log` for errors

**Config changes not working?**
- Some mods only read configs at startup - restart the game
- Make sure you clicked "Save Changes"

## License

**All Rights Reserved**

You are permitted to:
- ✅ Use this mod for personal use
- ✅ Share/repost this mod with proper credit to me

You are NOT permitted to:
- ❌ Modify, decompile, or create derivative works
- ❌ Redistribute without credit
- ❌ Use in commercial projects

When sharing, please credit: **Don Panino** as the original author.
