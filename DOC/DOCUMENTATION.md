# OneStream Code Utility - Complete Documentation

## Table of Contents
1. [Overview](#overview)
2. [Installation & Setup](#installation--setup)
3. [Free Features](#free-features)
4. [Premium Features](#premium-features)
5. [Commands Reference](#commands-reference)
6. [Configuration Options](#configuration-options)
7. [File Structure & Organization](#file-structure--organization)
8. [Troubleshooting](#troubleshooting)

---

## Overview

OneStream Code Utility is a comprehensive VS Code/Cursor extension that enables developers to manage OneStream business rules, execute SQL queries, monitor errors, and maintain version control through Git integration.

### Key Benefits
- **Version Control**: Enable Git-based team development for OneStream
- **Direct Database Access**: Execute SQL queries without leaving your IDE
- **Error Monitoring**: Real-time error log viewing and filtering
- **Rule Synchronization**: Bi-directional sync between local files and OneStream
- **XML Import/Export**: Seamless conversion between OneStream XML and editable files

### Architecture
- **Language**: TypeScript
- **Framework**: VS Code Extension API
- **Authentication**: Bearer token-based REST API
- **Storage**: Local file system with metadata tracking
- **Communication**: HTTPS REST API calls to OneStream

---

## Installation & Setup

### Prerequisites
- VS Code 1.60.0+ or Cursor IDE
- OneStream Version 7.0 or higher
- Network access to OneStream environment
- Git (recommended for version control)

### Installation Methods

#### VS Code Marketplace
1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X)
3. Search "OneStream Code Utility"
4. Click Install

#### Cursor IDE
1. Open Cursor
2. Go to Extensions (⇧⌘X)
3. Search "OneStream Code Utility"
4. Click Install

#### Manual Installation (VSIX)
1. Download the `.vsix` file
2. Open Command Palette (Ctrl+Shift+P)
3. Run "Extensions: Install from VSIX"
4. Select the downloaded file

### Initial Setup

#### 1. Create Workspace
```
mkdir my-onestream-project
cd my-onestream-project
code .  # or cursor .
```

#### 2. Setup Folder Structure
- Click OneStream icon in activity bar
- Run command: "OneStream: Setup Folder Structure"
- Creates standard OneStream folders:
  ```
  /Assemblies
  /Connector
  /ConditionalRule
  /CubeViewExtender
  /DashboardDataSet
  /DashboardExtender
  /DataQualityEventHandler
  /Extender
  /Finance
  /Parser
  /SmartIntegrationFunction
  /Spreadsheet
  /TransformationEventHandler
  /TransformationRule
  ```

#### 3. Configure Connection (Premium)
- Click connection status bar
- Add connection details:
  - Name: Friendly name for connection
  - Base URL: OneStream server URL
  - Application: OneStream application name
  - Bearer Token: Authentication token
  - Environment: dev/test/prod

---

## Free Features

### 1. Import OneStream Files

#### XML Import
**Command**: `OneStream: Import OneStream Files (XML/ZIP)`

**Process**:
1. Select XML or ZIP file
2. Automatically detects rule types
3. Organizes files into appropriate folders
4. Creates metadata for tracking

**Supported File Types**:
- ExtensibilityRules.xml
- FinanceRules.xml
- DataSources.xml
- ApplicationWorkspaces.xml
- TransformationRules.xml
- CubeViews.xml
- SmartIntegration.xml

**Rule Type Mapping**:
```
Extender → /Extender/[RuleName].vb
Finance → /Finance/[RuleName].vb
Connector → /Connector/[RuleName].vb
Parser → /Parser/[RuleName].vb
DashboardExtender → /DashboardExtender/[RuleName].vb
DashboardDataSet → /DashboardDataSet/[RuleName].vb
SmartIntegrationFunction → /SmartIntegrationFunction/[RuleName].vb
CubeViewExtender → /CubeViewExtender/[RuleName].vb
ConditionalRule → /ConditionalRule/[RuleName].vb
TransformationRule → /TransformationRule/[RuleName].sql
```

#### ZIP Import
- Automatically extracts and processes all XML files
- Maintains folder hierarchy
- Skips encrypted rules (protects IP)

#### Import from Clipboard
**Command**: `OneStream: Import Rules from Clipboard`
- Paste XML content directly
- Useful for single rule imports
- Automatic type detection

### 2. Export to OneStream XML

#### Generate XML
**Command**: `OneStream: Generate XML from Selected Files`

**Process**:
1. Select files in OneStream Explorer
2. Click Generate XML
3. Choose output location
4. Creates OneStream-compatible XML

**Features**:
- Multi-file selection
- Automatic XML structure generation
- Proper encoding (UTF-8 with BOM)
- OneStream version header

**XML Structure Generated**:
```xml
<?xml version="1.0" encoding="utf-8"?>
<OneStreamXF version="9.0.1.17403">
  <extensibilityRules>
    <rule>
      <name>RuleName</name>
      <type>Extender</type>
      <isGlobal>false</isGlobal>
      <accessGroup>Everyone</accessGroup>
      <maintenanceGroup>Administrators</maintenanceGroup>
      <businessRuleLanguageType>VisualBasic</businessRuleLanguageType>
      <sourceCode><![CDATA[...]]></sourceCode>
    </rule>
  </extensibilityRules>
</OneStreamXF>
```

#### Auto-ZIP Generation
- Configurable threshold (default: 2 files)
- Automatic packaging for multiple XMLs
- Ready for OneStream import

### 3. File Organization & Management

#### OneStream Explorer
**View**: Activity Bar → OneStream Icon

**Features**:
- Tree view of all OneStream files
- Custom icons per rule type
- Multi-select support
- Right-click context menus
- Selection counter in status bar

#### Selection Management
- **Select All**: Select entire folders
- **Select Application**: Select all files
- **Clear Selection**: Reset selection
- Visual indicators for selected files

#### Assembly Support
**Structure**:
```
/Assemblies
  /[WorkspaceName]
    /[MaintenanceUnit]
      /[AssemblyName]
        - File1.vb
        - File2.cs
```

**Features**:
- Hierarchical organization
- Language preservation (VB/C#)
- Reference tracking
- Compiler settings preservation

### 4. Metadata Management

#### Automatic Metadata Creation
**Location**: `.onestream-metadata/`

**Structure**:
```json
{
  "rules": {
    "RuleName": {
      "path": "/Extender/RuleName.vb",
      "type": "Extender",
      "businessRuleType": "Extender",
      "lastModified": "2024-01-01T00:00:00Z",
      "author": "username",
      "description": "Rule description",
      "accessGroup": "Everyone",
      "maintenanceGroup": "Administrators",
      "isGlobal": false,
      "businessRuleLanguageType": "VisualBasic"
    }
  }
}
```

#### Metadata Editor
**Command**: Right-click file → "Edit Metadata"

**Editable Fields**:
- Description
- Author
- Access Group
- Maintenance Group
- Is Global
- Custom properties

#### Metadata Operations
- **Check Metadata**: Create for all rules
- **Update Moved Files**: Fix paths after reorganization
- **Generate Report**: Export metadata summary

### 5. Project Setup Tools

#### Folder Structure Setup
**Command**: `OneStream: Setup Folder Structure`

**Creates**:
- All standard OneStream folders
- README.md with descriptions
- .gitignore with patterns
- .onestream-metadata folder

#### Gitignore Management
**Automatic Suggestions**:
- Connection files
- Bearer tokens
- Temporary files
- Build outputs

**Default .gitignore**:
```
.onestream-metadata/connections.json
*.tmp
*.bak
.DS_Store
Thumbs.db
node_modules/
dist/
*.log
```

---

## Premium Features

### 1. SQL Query Editor

#### Opening the Editor
**Command**: `OneStream: Open SQL Query Editor`
**Shortcut**: Cmd+Shift+Q (Mac) / Ctrl+Shift+Q (Windows)

#### Features
- **IntelliSense**: Auto-completion for OneStream tables
- **Syntax Highlighting**: SQL syntax coloring
- **Multiple Result Sets**: View multiple query results
- **Export Options**: CSV, Excel, JSON
- **Query History**: Recent queries saved
- **Execution Timer**: Track query performance

#### SQL Constraints
- ❌ No PRINT statements
- ❌ No GO statements
- ✅ SELECT statements only
- ✅ Maximum timeout: 600 seconds
- ✅ Row limit configurable

#### Database Connections
- **Framework Database**: System tables
- **Application Database**: App-specific data
- **External Databases**: Custom connections

#### Example Queries
```sql
-- Get recent error logs
SELECT TOP 10 * 
FROM ErrorLog 
WHERE ErrorTime > DATEADD(hour, -24, GETDATE())
ORDER BY ErrorTime DESC

-- Check user permissions
SELECT u.UserName, r.RoleName, p.PermissionName
FROM Users u
JOIN UserRoles ur ON u.UserId = ur.UserId
JOIN Roles r ON ur.RoleId = r.RoleId
JOIN RolePermissions rp ON r.RoleId = rp.RoleId
JOIN Permissions p ON rp.PermissionId = p.PermissionId
WHERE u.UserName = 'current_user'

-- Business rule information
SELECT Name, BusinessRuleType, TimeModified, IsEncrypted
FROM BusinessRule
WHERE BusinessRuleType = 'Extender'
ORDER BY TimeModified DESC
```

### 2. Error Log Viewer

#### Opening Error Logs
**Command**: `OneStream: View Error Logs`
**Status Bar**: Click error icon

#### Features
- **Real-time Updates**: Auto-refresh option
- **Advanced Filtering**:
  - By username
  - By error level (0-3)
  - By time range
  - By application
  - Text search
- **Detail View**:
  - Stack traces
  - Memory usage
  - Source code location
  - Fault messages
- **Export**: Save logs to text/CSV

#### Error Levels
- **0**: Information
- **1**: Warning
- **2**: Error
- **3**: Critical

#### Configuration
```json
{
  "onestream.errorLog.recordLimit": 50,
  "onestream.errorLog.username": "",
  "onestream.errorLog.autoRefresh": false,
  "onestream.errorLog.refreshInterval": 30
}
```

### 3. Rule Synchronization

#### Pull All Rules
**Command**: `OneStream: Pull All Unencrypted Rules`

**Process**:
1. Connects to OneStream database
2. Queries BusinessRule table
3. Downloads all unencrypted rules
4. Organizes by type
5. Creates/updates local files
6. Updates metadata

#### Pull Selected Rules
**Command**: `OneStream: Pull Selected Rules from Database`
- Works with multi-selection
- Batch processing
- Progress indication

#### Pull Single Rule
**Command**: `OneStream: Pull Rule from Database`
- Quick pick dialog
- Search by name
- Type filtering

#### Check Sync Status
**Command**: `OneStream: Check Sync Status with Database`

**Status Types**:
- ✅ **In Sync**: Local matches database
- ⚠️ **Out of Sync**: Database has newer version
- ➡️ **Local Only**: Not in database
- ⬅️ **Remote Only**: Not local

**Sync Report**:
```markdown
# Sync Status Report
Generated: 2024-01-01 12:00:00

## Summary
- Total Rules: 50
- In Sync: 40
- Out of Sync: 5
- Local Only: 3
- Remote Only: 2

## Out of Sync Rules
| Rule Name | Type | Local Modified | Remote Modified |
|-----------|------|----------------|-----------------|
| Rule1 | Extender | 2024-01-01 | 2024-01-02 |
```

### 4. Connection Management

#### Adding Connections
**Location**: Connections Panel in OneStream Explorer

**Required Fields**:
- **Name**: Display name
- **Base URL**: https://your-onestream-server
- **Application**: OneStream app name
- **Bearer Token**: Authentication token

**Optional Fields**:
- **Environment**: dev/test/prod
- **Token Expiry**: Expiration date
- **Framework Connection**: System DB access

#### Connection Features
- **Multiple Connections**: Switch between environments
- **Token Monitoring**: Expiration warnings
- **Status Indicators**:
  - 🟢 Dev environment
  - 🟡 Test environment
  - 🔴 Production environment
- **Auto-refresh**: Token renewal reminders

#### Security
- Tokens stored encrypted locally
- No cloud storage
- Direct OneStream connection
- HTTPS only

### 5. AI Assistant Integration

#### Setup AI Assistant
**Command**: `OneStream: Setup AI Assistant Documentation`

**Creates**:
1. **CLAUDE.md**: Instructions for Claude/Cursor
2. **.cursorrules**: Cursor-specific configuration

**CLAUDE.md Content**:
- Project structure explanation
- OneStream-specific patterns
- SQL constraints
- Error handling guidance
- Testing workflows

**Integration Support**:
- Claude (Anthropic)
- Cursor IDE
- GitHub Copilot
- Custom AI tools

---

## Commands Reference

### Free Commands

| Command | Description | Shortcut |
|---------|-------------|----------|
| Import OneStream Files | Import XML/ZIP files | - |
| Import from Clipboard | Import XML from clipboard | - |
| Generate XML | Export selected to XML | - |
| Select All Rules | Select folder contents | - |
| Select Application | Select all files | - |
| Clear Selection | Reset selection | - |
| Preview XML | Preview before export | - |
| Setup Folder Structure | Create OneStream folders | - |
| Edit Metadata | Edit rule metadata | Right-click |
| Check Metadata | Create missing metadata | - |
| Generate Metadata Report | Export metadata summary | - |

### Premium Commands

| Command | Description | Shortcut |
|---------|-------------|----------|
| Open SQL Query Editor | Execute SQL queries | Cmd/Ctrl+Shift+Q |
| View Error Logs | View OneStream errors | - |
| Pull All Rules | Download all rules | - |
| Pull Selected Rules | Download selected | - |
| Pull Rule | Download single rule | - |
| Check Sync Status | Compare with database | - |
| Setup AI Assistant | Configure AI helpers | - |

### License Commands

| Command | Description |
|---------|-------------|
| Start Free Trial | Begin 14-day trial |
| Activate License | Enter license key |
| View License Status | Check license info |
| Reset License | Clear license (testing) |

---

## Configuration Options

### Settings (settings.json)

```json
{
  // Export Settings
  "onestream.defaultExportPath": "./GeneratedXML",
  "onestream.autoZipThreshold": 2,
  
  // XML Formatting
  "onestream.xmlFormatting.indent": 2,
  "onestream.xmlFormatting.newlineAfterElements": true,
  "onestream.xmlHeader.version": "9.0.1.17403",
  
  // File Filters
  "onestream.includeEmptyFolders": false,
  "onestream.fileFilters.excludePatterns": ["*.tmp", "*.bak"],
  
  // Sync Settings
  "onestream.autoCheckSyncStatus": false,
  "onestream.syncCheckInterval": 300000,
  
  // SQL Settings
  "onestream.sql.schemaLoadTimeout": 120,
  "onestream.sql.queryExecutionTimeout": 120,
  
  // Error Log Settings
  "onestream.errorLog.recordLimit": 50,
  "onestream.errorLog.username": "",
  "onestream.errorLog.autoRefresh": false,
  "onestream.errorLog.refreshInterval": 30,
  
  // Metadata Settings
  "onestream.defaultAuthor": "",
  "onestream.autoCreateMetadata": true,
  
  // License Settings
  "onestream.licenseKey": "",
  "onestream.licenseServerUrl": "https://vscode-license.onpointepm.co",
  
  // Custom Folders
  "onestream.customFolders": []
}
```

### Environment Variables

```bash
# License server (for testing)
ONESTREAM_LICENSE_SERVER=https://custom-server.com

# Debug mode
ONESTREAM_DEBUG=true

# Disable connection validation
ONESTREAM_SKIP_CONNECTION_CHECK=true
```

---

## File Structure & Organization

### Project Structure
```
project-root/
├── .onestream-metadata/
│   ├── metadata.json       # Rule metadata
│   └── connections.json    # Connection configs
├── .vscode/
│   └── settings.json       # VS Code settings
├── Assemblies/             # Assembly projects
│   └── [Workspace]/
│       └── [MaintenanceUnit]/
│           └── [Assembly]/
│               ├── AssemblyInfo.json
│               └── *.vb/cs files
├── Connector/              # Connector rules
├── Extender/              # Extender rules
├── Finance/               # Finance rules
├── Parser/                # Parser rules
├── DashboardExtender/     # Dashboard extenders
├── DashboardDataSet/      # Dashboard datasets
├── SmartIntegrationFunction/ # SI functions
├── TransformationRule/    # Transformation rules
├── .gitignore            # Git ignore patterns
└── README.md             # Project documentation
```

### Metadata Structure
```json
{
  "version": "1.0.0",
  "lastUpdated": "2024-01-01T00:00:00Z",
  "rules": {
    "RuleName": {
      "path": "/Extender/RuleName.vb",
      "type": "Extender",
      "businessRuleType": "Extender",
      "lastModified": "2024-01-01T00:00:00Z",
      "author": "developer",
      "description": "Rule description",
      "accessGroup": "Everyone",
      "maintenanceGroup": "Administrators",
      "isGlobal": false,
      "businessRuleLanguageType": "VisualBasic",
      "referencedAssemblies": [],
      "pulledFromDatabase": false,
      "pullTimestamp": null,
      "syncStatus": "unknown"
    }
  },
  "assemblies": {
    "AssemblyName": {
      "workspace": "WorkspaceName",
      "maintenanceUnit": "Default",
      "path": "/Assemblies/Workspace/Default/Assembly",
      "files": ["File1.vb", "File2.vb"],
      "compilerLanguage": "VisualBasic",
      "referencedAssemblies": []
    }
  }
}
```

### Connection Storage
```json
{
  "connections": [
    {
      "id": "uuid",
      "name": "Production",
      "baseUrl": "https://onestream.company.com",
      "applicationName": "MainApp",
      "bearerToken": "encrypted_token",
      "environment": "prod",
      "isActive": true,
      "createdAt": "2024-01-01T00:00:00Z",
      "lastUsed": "2024-01-01T12:00:00Z",
      "tokenExpiresAt": "2024-02-01T00:00:00Z"
    }
  ]
}
```

---

## Troubleshooting

### Common Issues

#### 1. Connection Failed
**Error**: "Failed to connect to OneStream"

**Solutions**:
- Verify network connectivity
- Check bearer token validity
- Confirm server URL is correct
- Ensure application name matches
- Check firewall settings

#### 2. Import Fails
**Error**: "Failed to import XML"

**Solutions**:
- Verify XML is valid OneStream format
- Check file encoding (should be UTF-8)
- Ensure not corrupted
- Try importing single file instead of ZIP

#### 3. SQL Query Timeout
**Error**: "Query execution timeout"

**Solutions**:
- Increase timeout in settings
- Optimize query performance
- Add appropriate WHERE clauses
- Check for blocking queries

#### 4. Sync Status Error
**Error**: "Failed to check sync status"

**Solutions**:
- Verify database connection
- Check user permissions
- Ensure BusinessRule table access
- Confirm rule names match

#### 5. License Activation Failed
**Error**: "Invalid license key"

**Solutions**:
- Check key format (XXXXXX-XXXXXX-XXXXXX-XXXXXX)
- Verify email matches purchase
- Check internet connection
- Contact support if persistent

### Debug Mode

Enable debug logging:
```json
{
  "onestream.debug": true,
  "onestream.logLevel": "verbose"
}
```

View logs:
1. Open Output panel (View → Output)
2. Select "OneStream Code Utility" from dropdown

### Performance Tips

1. **Large Projects**:
   - Use .gitignore for generated files
   - Limit sync checks to selected files
   - Increase timeout for large queries

2. **Slow Imports**:
   - Import smaller batches
   - Use ZIP for multiple files
   - Check available disk space

3. **Memory Issues**:
   - Reduce error log limit
   - Clear query history regularly
   - Close unused panels

### Getting Help

1. **Documentation**: GitHub Wiki
2. **Issues**: GitHub Issues page
3. **Community**: GitHub Discussions
4. **Support**: [GitHub Issues](https://github.com/Joren73/onestream-xml-generator-issues/issues)

---

## Appendix

### Rule Type Mappings

| OneStream Type | File Extension | XML Element |
|----------------|---------------|-------------|
| Extender | .vb/.cs | extensibilityRules |
| Finance | .vb/.cs | financeRules |
| Connector | .vb/.cs | dataSources |
| Parser | .vb/.cs | dataSources |
| DashboardExtender | .vb/.cs | applicationWorkspaces |
| DashboardDataSet | .vb/.cs | applicationWorkspaces |
| SmartIntegrationFunction | .vb/.cs | smartIntegration |
| CubeViewExtender | .vb/.cs | cubeViews |
| TransformationRule | .sql | transformationRules |
| ConditionalRule | .vb/.cs | transformationRules |

### File Naming Conventions

```
/RuleType/RuleName.extension

Examples:
/Extender/MyExtenderRule.vb
/Finance/FinanceCalculation.cs
/TransformationRule/DataTransform.sql
/Assemblies/Workspace1/Default/MyAssembly/AssemblyFile.vb
```

### Version History

- **5.0.0**: Free trial system, connection validation
- **4.8.0**: SQL Editor, Error Logs
- **4.0.0**: Premium features introduction
- **3.0.0**: Visual metadata editor
- **2.5.0**: Assembly support
- **2.0.0**: Sync capabilities
- **1.0.0**: Initial release

---

*Last Updated: 2024*