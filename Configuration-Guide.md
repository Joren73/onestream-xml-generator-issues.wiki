# Configuration Guide

Comprehensive guide to configuring the OneStream Code Utility extension through VS Code settings, environment variables, and configuration files.

## Table of Contents
- [Configuration Methods](#configuration-methods)
- [Settings Reference](#settings-reference)
- [Environment Variables](#environment-variables)
- [Configuration Files](#configuration-files)
- [Connection Configuration](#connection-configuration)
- [Performance Tuning](#performance-tuning)
- [Security Settings](#security-settings)
- [Troubleshooting Configuration](#troubleshooting-configuration)

## Configuration Methods

### 1. VS Code Settings (settings.json)

Access via:
- **GUI**: File → Preferences → Settings → Extensions → OneStream
- **JSON**: File → Preferences → Settings → Open Settings (JSON)
- **Command**: `Preferences: Open Settings (JSON)`

#### Scope Levels
- **User Settings**: Apply to all projects
- **Workspace Settings**: Project-specific
- **Folder Settings**: Multi-root workspace specific

### 2. Environment Variables

Set system-wide or terminal-specific:
```bash
# Windows
set ONESTREAM_DEBUG=true

# macOS/Linux
export ONESTREAM_DEBUG=true

# .env file
ONESTREAM_DEBUG=true
ONESTREAM_LICENSE_SERVER=https://custom-server.com
```

### 3. Configuration Files

Project-specific files:
- `.onestream/config.json` - Extension configuration
- `.onestream-metadata/connections.json` - Connection settings
- `.vscode/settings.json` - VS Code workspace settings

## Settings Reference

### Core Settings

Based on actual implementation, all settings are workspace or user configurable.

### Available Settings

Based on the actual implementation, these settings are available:

```json
{
  // Export Settings
  "onestream.defaultExportPath": "./GeneratedXML",
  "onestream.autoZipThreshold": 2,
  
  // XML Formatting
  "onestream.xmlFormatting.indent": 2,
  "onestream.xmlFormatting.newlineAfterElements": true,
  "onestream.xmlHeader.version": "9.0.1.17403",
  
  // File Organization
  "onestream.includeEmptyFolders": false,
  "onestream.fileFilters.excludePatterns": ["*.tmp", "*.bak"],
  "onestream.customFolders": [],
  
  // Metadata Settings
  "onestream.defaultAuthor": "",
  "onestream.autoCreateMetadata": true
}
```

### SQL Editor Settings (Premium)

```json
{
  // SQL Query Execution
  "onestream.sql.schemaLoadTimeout": 120,      // 30-600 seconds
  "onestream.sql.queryExecutionTimeout": 120   // 30-600 seconds
}
```

### Error Log Settings (Premium)

```json
{
  // Error Log Viewer
  "onestream.errorLog.recordLimit": 10,        // 1-100 records
  "onestream.errorLog.username": "",           // Default username filter
  "onestream.errorLog.autoRefresh": false,     // Enable auto-refresh
  "onestream.errorLog.refreshInterval": 30     // Seconds (minimum 30)
}
```

### Synchronization Settings (Premium)

```json
{
  // Sync Behavior
  "onestream.autoCheckSyncStatus": false,      // Check on project open
  "onestream.syncCheckInterval": 300000        // Milliseconds between checks
}
```

### License Settings

```json
{
  // License Configuration
  "onestream.licenseKey": "",
  "onestream.licenseServerUrl": "https://vscode-license.onpointepm.co"
}
```

## Complete Settings List

### All Available Settings

```json
{
  // Export/Import
  "onestream.defaultExportPath": "./GeneratedXML",
  "onestream.autoZipThreshold": 2,
  
  // XML Formatting
  "onestream.xmlFormatting.indent": 2,
  "onestream.xmlFormatting.newlineAfterElements": true,
  "onestream.xmlHeader.version": "9.0.1.17403",
  
  // File Organization
  "onestream.includeEmptyFolders": false,
  "onestream.fileFilters.excludePatterns": ["*.tmp", "*.bak"],
  "onestream.customFolders": [],
  
  // Metadata
  "onestream.defaultAuthor": "",
  "onestream.autoCreateMetadata": true,
  
  // Synchronization (Premium)
  "onestream.autoCheckSyncStatus": false,
  "onestream.syncCheckInterval": 300000,
  
  // SQL Editor (Premium)
  "onestream.sql.schemaLoadTimeout": 120,
  "onestream.sql.queryExecutionTimeout": 120,
  
  // Error Logs (Premium)
  "onestream.errorLog.recordLimit": 10,
  "onestream.errorLog.username": "",
  "onestream.errorLog.autoRefresh": false,
  "onestream.errorLog.refreshInterval": 30,
  
  // License
  "onestream.licenseKey": "",
  "onestream.licenseServerUrl": "https://vscode-license.onpointepm.co"
}
```

## Configuration Files

### .onestream/config.json

Project-level configuration:

```json
{
  "version": "1.0.0",
  "project": {
    "name": "MainApplication",
    "description": "OneStream Main Application Rules",
    "author": "Development Team",
    "created": "2024-01-01T00:00:00Z"
  },
  "settings": {
    "autoSync": true,
    "syncInterval": 3600000,
    "defaultConnection": "production",
    "xmlVersion": "9.0.1.17403"
  },
  "rules": {
    "naming": {
      "pattern": "{type}_{name}",
      "caseStyle": "PascalCase"
    },
    "organization": {
      "groupByType": true,
      "createSubfolders": false
    }
  },
  "customFolders": [
    {
      "name": "Utilities",
      "path": "/Utilities",
      "description": "Shared utility functions"
    }
  ]
}
```

### .onestream-metadata/connections.json

Connection storage (encrypted):

```json
{
  "connections": [
    {
      "id": "prod-001",
      "name": "Production",
      "baseUrl": "https://onestream.company.com",
      "application": "MainApp",
      "environment": "production",
      "bearerToken": "[encrypted]",
      "tokenExpiry": "2024-12-31T23:59:59Z",
      "isDefault": true,
      "created": "2024-01-01T00:00:00Z",
      "lastUsed": "2024-01-15T10:30:00Z",
      "settings": {
        "timeout": 60000,
        "retryAttempts": 5
      }
    }
  ],
  "encryption": {
    "method": "AES-256",
    "keyDerivation": "PBKDF2"
  }
}
```

### .vscode/settings.json

Workspace-specific settings:

```json
{
  // OneStream workspace settings
  "onestream.export.defaultPath": "./exports",
  "onestream.sync.autoCheckOnOpen": true,
  "onestream.metadata.defaultAuthor": "TeamName",
  
  // Editor settings for OneStream files
  "[vb]": {
    "editor.tabSize": 4,
    "editor.insertSpaces": true,
    "editor.formatOnSave": true
  },
  
  // File associations
  "files.associations": {
    "*.osxml": "xml",
    "*.osr": "vb"
  },
  
  // Search exclusions
  "search.exclude": {
    "**/GeneratedXML": true,
    "**/.onestream-metadata": true,
    "**/backups": true
  }
}
```

## Connection Configuration

### Adding a Connection

```json
{
  "name": "Development",
  "baseUrl": "https://dev.onestream.local",
  "application": "DevApp",
  "bearerToken": "Bearer eyJ0eXAiOi...",
  "environment": "development",
  "settings": {
    "timeout": 30000,
    "database": "Framework",
    "enableCache": true,
    "cacheTimeout": 300000
  }
}
```

### Connection Security

1. **Token Storage**
   - Encrypted using machine key
   - Never stored in plain text
   - Separate from project files

2. **Token Rotation**
   ```json
   {
     "onestream.connection.tokenRotation": true,
     "onestream.connection.tokenWarningDays": 7,
     "onestream.connection.tokenExpiryAction": "prompt"
   }
   ```

3. **SSL Configuration**
   ```json
   {
     "onestream.connection.strictSSL": true,
     "onestream.connection.rejectUnauthorized": true,
     "onestream.connection.certificatePath": "/path/to/cert.pem"
   }
   ```

## Performance Tuning

### Large Projects

```json
{
  // Optimize for 100+ rules
  "onestream.performance.lazyLoad": true,
  "onestream.performance.cacheMetadata": true,
  "onestream.performance.indexFiles": true,
  "onestream.performance.batchOperations": true,
  
  // Memory management
  "onestream.performance.maxMemory": 512,
  "onestream.performance.gcInterval": 60000,
  
  // File operations
  "onestream.performance.asyncFileOps": true,
  "onestream.performance.fileBufferSize": 65536
}
```

### Network Optimization

```json
{
  // Connection pooling
  "onestream.network.poolSize": 5,
  "onestream.network.keepAlive": true,
  "onestream.network.keepAliveTimeout": 60000,
  
  // Compression
  "onestream.network.compression": true,
  "onestream.network.compressionLevel": 6,
  
  // Caching
  "onestream.network.cacheRequests": true,
  "onestream.network.cacheTimeout": 300000,
  "onestream.network.cacheSize": 100
}
```

### UI Responsiveness

```json
{
  // Debouncing
  "onestream.ui.debounceDelay": 300,
  "onestream.ui.throttleEvents": true,
  
  // Virtual scrolling
  "onestream.ui.virtualScroll": true,
  "onestream.ui.pageSize": 50,
  
  // Progressive loading
  "onestream.ui.progressiveLoad": true,
  "onestream.ui.loadBatchSize": 20
}
```

## Security Settings

### Credential Management

```json
{
  // Credential storage
  "onestream.security.storeCredentials": false,
  "onestream.security.credentialProvider": "system",
  "onestream.security.keychain": true,
  
  // Token security
  "onestream.security.tokenEncryption": "AES-256",
  "onestream.security.tokenTimeout": 28800000,
  "onestream.security.clearTokenOnExit": true
}
```

### Audit Settings

```json
{
  // Audit logging
  "onestream.audit.enabled": true,
  "onestream.audit.logLevel": "all",
  "onestream.audit.logLocation": ".onestream/audit.log",
  "onestream.audit.includeUserInfo": true,
  "onestream.audit.includeTimestamps": true,
  
  // Actions to audit
  "onestream.audit.actions": [
    "connection.create",
    "connection.delete",
    "rule.pull",
    "rule.export",
    "sql.execute"
  ]
}
```

### Data Protection

```json
{
  // Sensitive data
  "onestream.privacy.maskPasswords": true,
  "onestream.privacy.maskTokens": true,
  "onestream.privacy.clearClipboard": true,
  
  // File security
  "onestream.privacy.secureDelete": true,
  "onestream.privacy.encryptBackups": true,
  "onestream.privacy.backupPassword": ""
}
```

## Troubleshooting Configuration

### Validating Settings

Check configuration validity:
```
Command Palette → OneStream: Validate Configuration
```

### Reset to Defaults

Reset all settings:
```
Command Palette → OneStream: Reset Settings to Default
```

### Common Issues

#### Settings Not Applied

**Problem**: Changes don't take effect

**Solutions**:
1. Check setting scope (user vs workspace)
2. Reload VS Code window
3. Check for syntax errors in JSON
4. Verify setting names are correct

#### Conflicting Settings

**Problem**: Settings conflict between scopes

**Resolution Priority**:
1. Folder settings (highest)
2. Workspace settings
3. User settings
4. Default settings (lowest)

#### Environment Variables Not Working

**Problem**: Environment variables ignored

**Solutions**:
1. Restart VS Code after setting
2. Check variable names (case-sensitive)
3. Use integrated terminal for testing
4. Verify no spaces in values

### Debug Configuration

Enable detailed logging:

```json
{
  "onestream.debug": true,
  "onestream.logLevel": "trace",
  "onestream.verboseLogging": true,
  "onestream.performance.monitoring": true,
  "onestream.network.logRequests": true
}
```

View debug output:
1. Open Output panel
2. Select "OneStream Code Utility"
3. Review detailed logs

---

**Related Documentation**
- [Installation & Setup](Installation-Setup) - Initial configuration
- [Commands Reference](Commands-Reference) - Command configuration
- [Troubleshooting](Troubleshooting) - Configuration issues