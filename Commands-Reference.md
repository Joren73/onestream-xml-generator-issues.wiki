# Commands Reference

Complete reference for all OneStream Code Utility commands available in VS Code/Cursor.

## Table of Contents
- [Free Commands](#free-commands)
- [Premium Commands](#premium-commands)
- [License Commands](#license-commands)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Context Menu Commands](#context-menu-commands)

## Free Commands

### Import/Export Commands

| Command | Description | Access |
|---------|-------------|--------|
| `OneStream: Import OneStream Files (XML/ZIP)` | Import XML or ZIP files from OneStream | Command Palette |
| `OneStream: Import Rules from Clipboard` | Import XML content from clipboard | Command Palette |
| `OneStream: Generate XML from Selected Files` | Export selected files to OneStream XML | Command Palette, Context Menu |
| `OneStream: Preview XML` | Preview XML before generation | Context Menu |
| `OneStream: Generate Assembly XML` | Create XML for assembly import | Context Menu |

### File Management Commands

| Command | Description | Access |
|---------|-------------|--------|
| `OneStream: Select All Rules in Folder` | Select all files in current folder | OneStream Explorer |
| `OneStream: Select Application` | Select all files in project | OneStream Explorer |
| `OneStream: Clear Selection` | Clear all file selections | OneStream Explorer |
| `OneStream: Invert Selection` | Toggle selection state | OneStream Explorer |
| `OneStream: Show Selected Files` | Display selected files list | Status Bar |

### Project Setup Commands

| Command | Description | Access |
|---------|-------------|--------|
| `OneStream: Setup Folder Structure` | Create standard OneStream folders | Command Palette |
| `OneStream: Create Basic Project` | Initialize basic project template | Command Palette |
| `OneStream: Create Team Project` | Setup project for team use | Command Palette |
| `OneStream: Update .gitignore` | Add OneStream patterns to gitignore | Command Palette |

### Metadata Commands

| Command | Description | Access |
|---------|-------------|--------|
| `OneStream: Edit Metadata` | Open metadata editor for file | Context Menu |
| `OneStream: Check Metadata` | Create missing metadata | Command Palette |
| `OneStream: Update Moved Files` | Fix metadata paths after moves | Command Palette |
| `OneStream: Generate Metadata Report` | Export metadata summary | Command Palette |
| `OneStream: Clean Orphaned Metadata` | Remove unused metadata entries | Command Palette |

## Premium Commands

### SQL Commands

| Command | Description | Access |
|---------|-------------|--------|
| `OneStream: Open SQL Query Editor` | Open SQL query interface | Command Palette, Status Bar |
| `OneStream: Execute Query` | Run current SQL query | SQL Editor |
| `OneStream: Export Query Results` | Export results to file | SQL Editor |
| `OneStream: View Query History` | Show previous queries | SQL Editor |
| `OneStream: Clear Query History` | Remove saved queries | SQL Editor |

### Error Log Commands

| Command | Description | Access |
|---------|-------------|--------|
| `OneStream: View Error Logs` | Open error log viewer | Command Palette, Status Bar |
| `OneStream: Refresh Error Logs` | Update error log display | Error Viewer |
| `OneStream: Export Error Logs` | Save errors to file | Error Viewer |
| `OneStream: Clear Error Filter` | Reset all filters | Error Viewer |
| `OneStream: Toggle Auto-Refresh` | Enable/disable auto-update | Error Viewer |

### Synchronization Commands

| Command | Description | Access |
|---------|-------------|--------|
| `OneStream: Pull All Unencrypted Rules` | Download all accessible rules | Command Palette |
| `OneStream: Pull Selected Rules from Database` | Download selected rules | Context Menu |
| `OneStream: Pull Rule from Database` | Download single rule | Command Palette |
| `OneStream: Check Sync Status with Database` | Compare local vs database | Command Palette |
| `OneStream: Generate Sync Report` | Create sync status report | Command Palette |

### Connection Commands

| Command | Description | Access |
|---------|-------------|--------|
| `OneStream: Add Connection` | Create new OneStream connection | Connections Panel |
| `OneStream: Edit Connection` | Modify existing connection | Connections Panel |
| `OneStream: Remove Connection` | Delete connection | Connections Panel |
| `OneStream: Test Connection` | Verify connection works | Connections Panel |
| `OneStream: Switch Connection` | Change active connection | Status Bar |
| `OneStream: Refresh Token` | Update bearer token | Connections Panel |

### AI Assistant Commands

| Command | Description | Access |
|---------|-------------|--------|
| `OneStream: Setup AI Assistant Documentation` | Create AI helper files | Command Palette |
| `OneStream: Generate AI Context` | Create project context | Command Palette |
| `OneStream: Update AI Rules` | Refresh AI configuration | Command Palette |

## License Commands

| Command | Description | Access |
|---------|-------------|--------|
| `OneStream: Start Free Trial` | Begin 14-day trial | Command Palette |
| `OneStream: Activate License` | Enter license key | Command Palette |
| `OneStream: View License Status` | Check license information | Command Palette |
| `OneStream: Deactivate License` | Remove license | Command Palette |
| `OneStream: Purchase License` | Open purchase page | Command Palette |

## Keyboard Shortcuts

### Default Shortcuts

| Action | Windows/Linux | macOS |
|--------|--------------|-------|
| Open SQL Editor | `Ctrl+Shift+Q` | `Cmd+Shift+Q` |
| Generate XML | `Ctrl+Shift+G` | `Cmd+Shift+G` |
| Import Files | `Ctrl+Shift+I` | `Cmd+Shift+I` |
| Edit Metadata | `Ctrl+Shift+M` | `Cmd+Shift+M` |
| View Error Logs | `Ctrl+Shift+E` | `Cmd+Shift+E` |
| Pull from Database | `Ctrl+Shift+P` | `Cmd+Shift+P` |
| Select All in Folder | `Ctrl+A` | `Cmd+A` |
| Clear Selection | `Esc` | `Esc` |

### Customizing Shortcuts

1. Open Keyboard Shortcuts
   - File → Preferences → Keyboard Shortcuts
   - Or press: `Ctrl+K Ctrl+S`

2. Search for "OneStream"

3. Click pencil icon next to command

4. Press new key combination

5. Press Enter to save

### Example Custom Shortcuts

```json
// keybindings.json
[
  {
    "key": "alt+s",
    "command": "onestream.openSqlEditor"
  },
  {
    "key": "alt+e",
    "command": "onestream.viewErrorLogs"
  },
  {
    "key": "alt+g",
    "command": "onestream.generateXml"
  }
]
```

## Context Menu Commands

### File Explorer Context Menu

Right-click on files in VS Code Explorer:

| Command | Available On | Description |
|---------|--------------|-------------|
| Generate XML | .vb, .cs, .sql files | Create OneStream XML |
| Edit Metadata | OneStream files | Open metadata editor |
| Pull from Database | OneStream files | Update from database |
| Preview XML | OneStream files | Preview before export |

### OneStream Explorer Context Menu

Right-click in OneStream Explorer panel:

| Command | Available On | Description |
|---------|--------------|-------------|
| Select All | Folders | Select folder contents |
| Generate XML | Selected files | Export to XML |
| Pull Selected | Selected files | Update from database |
| Clear Selection | Any | Reset selections |
| Refresh | Panel | Update file list |

### Editor Context Menu

Right-click in code editor:

| Command | Available On | Description |
|---------|--------------|-------------|
| Open SQL Editor | Any file | Launch SQL interface |
| View Metadata | OneStream files | Show file metadata |
| Compare with Database | OneStream files | Check sync status |

## Command Palette

Access all commands via Command Palette:
- Windows/Linux: `Ctrl+Shift+P`
- macOS: `Cmd+Shift+P`

Type "OneStream" to filter commands

### Search Tips
- Use partial matching: "sql" finds SQL commands
- Use abbreviations: "oxg" finds "OneStream: Generate XML"
- Recent commands appear first

## Status Bar Commands

Click status bar items for quick access:

| Item | Click Action | Right-Click Action |
|------|--------------|-------------------|
| OneStream Connection | Switch connection | Edit connection |
| SQL Icon | Open SQL Editor | View query history |
| Error Count | View error logs | Toggle auto-refresh |
| Selected Files | Show selection | Clear selection |
| Sync Status | Check sync | Generate report |

## Command Configuration

### Disable Commands

Hide unwanted commands in settings.json:
```json
{
  "onestream.commands.hidePremium": true,
  "onestream.commands.hideAdvanced": true
}
```

### Command Aliases

Create custom command aliases:
```json
{
  "onestream.commandAliases": {
    "sql": "onestream.openSqlEditor",
    "sync": "onestream.pullAllRules",
    "export": "onestream.generateXml"
  }
}
```

## Troubleshooting Commands

### Commands Not Appearing

1. Verify extension is installed
2. Check extension is enabled
3. Restart VS Code/Cursor
4. Check Output panel for errors

### Commands Not Working

1. Check license status (for premium)
2. Verify connection (for database commands)
3. Check file selection (for batch commands)
4. Review error messages

### Reset Commands

If commands stop working:
```
1. Command Palette → "Developer: Reload Window"
2. Disable/re-enable extension
3. Clear VS Code cache
4. Reinstall extension
```

---

**Need help?** Check [Troubleshooting](Troubleshooting) or [FAQ](FAQ)