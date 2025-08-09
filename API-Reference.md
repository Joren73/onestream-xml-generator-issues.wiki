# API Reference

Information about programmatic access to the OneStream Code Utility extension.

## Overview

The OneStream Code Utility extension **does not provide a public API**. All functionality is accessed through the VS Code/Cursor extension interface only.

## Access Methods

### Available Access
- **VS Code Commands**: Execute via Command Palette
- **GUI Interface**: Buttons, panels, and menus
- **Keyboard Shortcuts**: Limited shortcuts available

### Not Available
- ❌ **Public API**: No programmatic API access
- ❌ **Command-line Interface**: No CLI tools
- ❌ **External Integration**: Cannot be called from outside VS Code
- ❌ **Automation Scripts**: No scripting interface
- ❌ **REST API**: No web service endpoints
- ❌ **SDK**: No software development kit

## VS Code Command Execution

While there's no public API, you can execute extension commands through VS Code's built-in command interface:

### Command Palette
Access all commands through the Command Palette:
- Windows/Linux: `Ctrl+Shift+P`
- macOS: `Cmd+Shift+P`
- Type "OneStream" to see available commands

### Available Commands

#### Free Commands
- `OneStream: Import OneStream Files (XML/ZIP)`
- `OneStream: Import Rules from Clipboard`
- `OneStream: Generate XML from Selected Files`
- `OneStream: Setup Folder Structure`
- `OneStream: Edit Metadata`
- `OneStream: Check Metadata`

#### Premium Commands
- `OneStream: Open SQL Query Editor`
- `OneStream: View Error Logs`
- `OneStream: Pull All Unencrypted Rules`
- `OneStream: Pull Selected Rules from Database`
- `OneStream: Check Sync Status with Database`
- `OneStream: Setup AI Assistant Documentation`

### Keyboard Shortcuts

Only three keyboard shortcuts are provided:

| Command | Windows/Linux | macOS |
|---------|--------------|-------|
| Open SQL Query Editor | `Ctrl+Shift+Q` | `Cmd+Shift+Q` |
| View Error Logs | `Ctrl+Shift+E` | `Cmd+Shift+E` |
| Generate XML | Not assigned | Not assigned |

## Automation Limitations

### What You Cannot Do
- Call extension functions from scripts
- Integrate with CI/CD pipelines programmatically
- Batch process files via command line
- Schedule automated tasks
- Create custom extensions that interact with this one
- Access extension data programmatically

### Workarounds
- Use VS Code tasks for some automation
- Manual execution through VS Code interface
- Git hooks for version control integration
- Export/import files for external processing

## Data Storage

### Local Storage Only
All extension data is stored locally:
- **Metadata**: `.onestream-metadata/` folder
- **Connections**: Encrypted in metadata folder
- **Settings**: VS Code settings.json
- **Query History**: Local storage
- **No cloud storage**: Everything is local to machine

### File Formats
- **Metadata**: JSON format
- **Connections**: Encrypted JSON
- **Business Rules**: .vb, .cs, .sql files
- **XML Export**: Standard OneStream XML

## Integration Points

### Git Integration
- Standard Git workflow supported
- .gitignore templates provided
- No special Git features
- Manual commit/push required

### OneStream Integration
- **One-way sync**: Pull from OneStream only
- **No push capability**: Cannot push changes
- **REST API**: Uses OneStream's REST API
- **Bearer token**: Required for authentication

## Error Handling

### Error Output
Errors are displayed through:
- VS Code notification popups
- Output panel: "OneStream Code Utility"
- Status bar messages
- No programmatic error access

### Debugging
- Use VS Code Developer Tools
- Check Output panel for logs
- No debug API available

## Feature Limitations

### Cannot Be Extended
- No plugin architecture
- No extension points
- No hooks or callbacks
- No event subscriptions

### Cannot Be Automated
- No command-line interface
- No batch processing API
- No scheduled tasks
- No webhook support

## Alternative Solutions

If you need programmatic access:

### For Automation
- Consider using OneStream's native APIs directly
- Use PowerShell or Python with OneStream REST API
- Create custom OneStream business rules

### For Integration
- Export data and process externally
- Use file watchers for triggered actions
- Implement custom VS Code tasks

## Support

For feature requests regarding API access:
- Submit issues to: [GitHub Issues](https://github.com/Joren73/onestream-xml-generator-issues/issues)
- Note: API access is not currently planned

---

**Related Documentation**
- [Commands Reference](Commands-Reference) - Available VS Code commands
- [Configuration Guide](Configuration-Guide) - Extension settings
- [Free Features](Free-Features) - Core functionality