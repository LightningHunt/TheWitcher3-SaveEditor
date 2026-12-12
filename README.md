# TheWitcher3‑SaveEditor

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-9333ea?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-0d9488?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0284c7?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0891b2?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-1d4ed8?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

The **TheWitcher3‑SaveEditor** is a cross‑platform desktop application that allows players of *The Witcher 3: Wild Hunt* to inspect, modify, and backup their game save files. Built with Electron and TypeScript, it provides a clean, intuitive interface that works on Windows, macOS, and Linux. The editor focuses on safety and transparency: every change is logged, and the original save file is preserved before any modification is applied.

---

## Overview

*The Witcher 3* is known for its vast world, rich storytelling, and deep character progression. Over time, players often wish to tweak certain aspects of their saves—such as character statistics, inventory contents, or quest states—to experiment with different playstyles or to recover from a broken save. TheWitcher3‑SaveEditor gives you that power without the risk of corrupting your data.

Key design goals:

- **Non‑destructive**: All edits are applied to a copy of the original file; the source remains untouched.
- **Version‑aware**: The editor automatically detects the game’s save format and applies the correct parsing logic.
- **Extensible**: New modules can be added for future updates or for other games that use the same save structure.
- **Open‑source**: The code is publicly available, allowing community contributions and independent audits.

---

## Key Features

- **Save Discovery**
 The application automatically scans the standard save directories for Windows (`%USERPROFILE%\Documents\The Witcher 3\gamesaves`), macOS (`~/Documents/The Witcher 3/gamesaves`), and Linux (`~/.local/share/The Witcher 3/gamesaves`). Users can also specify custom paths.

- **Metadata Viewer**
 View detailed information about each save file: character name, level, experience, gold, quest progress, and the timestamp of the last save.

- **Stat Editor**
 Modify primary and secondary character statistics (e.g., Strength, Agility, Magic, Health, Stamina, Armor). The editor enforces logical limits (e.g., health cannot exceed maximum allowed by the game).

- **Inventory Management**
 Add, remove, or adjust quantities of items in the inventory. The interface lists items by type (weapons, armor, consumables, crafting materials) and provides quick filters.

- **Quest State Manipulation**
 Toggle the completion status of any quest or sub‑quest. This can be used to re‑experience certain story arcs or to unlock content that was previously inaccessible.

- **Save Backup & Restore**
 Automatically creates a timestamped backup of each save before any modification. Restoring a backup is a single click operation.

- **Undo/Redo Stack**
 Keep track of changes made during the session and revert or reapply them as needed.

- **Export & Import JSON**
 Export the current state of a save as a JSON file for documentation or sharing. Import a JSON file to apply a preset configuration to a new or existing save.

- **Log Viewer**
 All operations are recorded in a structured log file. This aids in troubleshooting and provides transparency into the editor’s actions.

---

## Configuration

The editor stores its configuration in a JSON file located at:

- **Windows**: `%APPDATA%\TheWitcher3-SaveEditor\config.json`
- **macOS**: `~/Library/Application Support/TheWitcher3-SaveEditor/config.json`
- **Linux**: `~/.config/TheWitcher3-SaveEditor/config.json`

### Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| `scanPaths` | Array of directories to scan for save files. | Standard OS‑specific path |
| `backupFolder` | Directory where backups are stored. | Same as the selected save file |
| `logLevel` | Logging verbosity (`error`, `warn`, `info`, `debug`). | `info` |
| `theme` | UI theme (`light`, `dark`). | `dark` |
| `autoUpdate` | Enable automatic update checks. | `true` |
| `maxUndoSteps` | Maximum number of undoable actions. | `50` |

You can edit the configuration file manually or through the editor’s *Settings* dialog. The application will reload the configuration at runtime without requiring a restart.

---

## Usage Steps

1. **Launch the Editor**
 Double‑click the application icon or run the executable from the command line. The first launch will display a welcome screen with a brief tutorial.

2. **Select a Save File**
 In the *Save Browser* pane, navigate to the desired save. Clicking on a file will load its metadata into the right‑hand pane.

3. **View Details**
 Inspect the character’s stats, inventory, and quest list. The *Overview* tab provides a quick snapshot, while the *Details* tab offers deeper information.

4. **Make Changes**
 - **Stats**: Click the value you wish to edit, type the new number, and press **Enter**.
 - **Inventory**: Use the *Add Item* button to include new items, or click the *Quantity* field to adjust amounts.
 - **Quests**: Toggle the checkbox next to each quest to mark it as completed or incomplete.

5. **Review the Log**
 The *Log* tab shows a chronological list of actions. Errors will appear in red; informational messages in blue.

6. **Apply Changes**
 When satisfied, click the **Save** button. The editor will create a backup, apply the modifications, and confirm success.

7. **Undo/Redo**
 Use the **Undo** (Ctrl+Z) and **Redo** (Ctrl+Y) shortcuts to navigate the change history.

8. **Export or Import**
 - **Export**: Choose *File → Export → JSON* to save the current state.
 - **Import**: Use *File → Import → JSON* to apply a preset to a selected save.

9. **Close the Application**
 The editor automatically saves the current session state; you can resume where you left off the next time you open it.

---

## Troubleshooting

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| **Application crashes on launch** | Incompatible Node/Electron version | Ensure the runtime matches the bundled version. Reinstall the app. |
| **Save not detected** | Wrong save directory or permissions | Verify that the save folder exists and that the user has read/write access. Add the path to `scanPaths` in the config. |
| **Changes are not reflected** | Backup created but not applied | Check the log for error messages. Verify that the save format matches the detected version. |
| **Inventory shows “Item not found”** | Item ID missing from the game's database | Update to the latest version of the editor, which includes the full item database. |
| **Undo stack is empty after save** | Undo buffer cleared on save | The editor clears the undo stack after a successful save to prevent accidental re‑application. Re‑apply changes manually if needed. |
| **Error: “File is locked”** | Another program (e.g., the game) is using the file | Close the game or any background process that might be accessing the save folder. |

If you encounter a problem that is not listed, please open an issue on GitHub with the following details:

- Operating system and version
- Editor version
- Full error message (copy from the log)
- Steps to reproduce

The community and maintainers will review the issue promptly.

---
