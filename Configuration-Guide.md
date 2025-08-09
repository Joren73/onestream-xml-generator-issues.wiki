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

```json
{
  // Extension Behavior
  "onestream.enabled": true,
  "onestream.autoActivate": true,
  "onestream.showWelcome": true,
  "onestream.checkForUpdates": true,
  
  // Logging
  "onestream.logLevel": "info",
  "onestream.debug": false,
  "onestream.verboseLogging": false,
  
  // UI Settings
  "onestream.showStatusBar": true,
  "onestream.showActivityBar": true,
  "onestream.confirmActions": true,
  "onestream.theme": "auto"
}
```

### Import/Export Settings

```json
{
  // Import Settings
  "onestream.import.organizeByType": true,
  "onestream.import.createMetadata": true,
  "onestream.import.skipEncrypted": true,
  "onestream.import.preserveTimestamps": false,
  "onestream.import.backupBeforeImport": true,
  
  // Export Settings
  "onestream.export.defaultPath": "./GeneratedXML",
  "onestream.export.autoZipThreshold": 2,
  "onestream.export.includeMetadata": true,
  "onestream.export.validateXml": true,
  "onestream.export.formatXml": true,
  
  // XML Formatting
  "onestream.xml.indent": 2,
  "onestream.xml.newlineAfterElements": true,
  "onestream.xml.preserveCData": true,
  "onestream.xml.encoding": "UTF-8",
  "onestream.xml.version": "9.0.1.17403"
}
```

### File Organization Settings

```json
{
  // Folder Structure
  "onestream.folders.createReadme": true,
  "onestream.folders.includeEmpty": false,
  "onestream.folders.customFolders": ["CustomRules", "Testing"],
  
  // File Filters
  "onestream.files.excludePatterns": ["*.tmp", "*.bak", "~*"],
  "onestream.files.includePatterns": ["*.vb", "*.cs", "*.sql"],
  "onestream.files.maxFileSize": 10485760,
  
  // Naming Conventions
  "onestream.naming.rulePrefix": "",
  "onestream.naming.ruleSuffix": "",
  "onestream.naming.caseStyle": "PascalCase"
}
```

### Metadata Settings

```json
{
  // Metadata Management
  "onestream.metadata.autoCreate": true,
  "onestream.metadata.updateOnSave": true,
  "onestream.metadata.includeAuthor": true,
  "onestream.metadata.defaultAuthor": "${env:USERNAME}",
  "onestream.metadata.trackHistory": true,
  "onestream.metadata.historyLimit": 50,
  
  // Metadata Fields
  "onestream.metadata.customFields": {
    "project": "MainProject",
    "team": "Development",
    "reviewStatus": "pending"
  }
}
```

### SQL Editor Settings (Premium)

```json
{
  // SQL Editor
  "onestream.sql.defaultDatabase": "Application",
  "onestream.sql.queryTimeout": 120,
  "onestream.sql.maxResults": 10000,
  "onestream.sql.schemaLoadTimeout": 60,
  "onestream.sql.enableIntellisense": true,
  "onestream.sql.autoComplete": true,
  
  // Query History
  "onestream.sql.saveHistory": true,
  "onestream.sql.historyLimit": 50,
  "onestream.sql.historyLocation": ".onestream/query-history.json",
  
  // Export Options
  "onestream.sql.defaultExportFormat": "csv",
  "onestream.sql.csvDelimiter": ",",
  "onestream.sql.includeHeaders": true
}
```

### Error Log Settings (Premium)

```json
{
  // Error Log Viewer
  "onestream.errorLog.recordLimit": 50,
  "onestream.errorLog.defaultUsername": "",
  "onestream.errorLog.defaultLevel": 1,
  "onestream.errorLog.dateRangeHours": 24,
  
  // Auto-refresh
  "onestream.errorLog.autoRefresh": false,
  "onestream.errorLog.refreshInterval": 30,
  
  // Notifications
  "onestream.errorLog.showNotifications": true,
  "onestream.errorLog.notificationLevel": 2,
  "onestream.errorLog.playSoundOnError": false,
  "onestream.errorLog.soundFile": ""
}
```

### Synchronization Settings (Premium)

```json
{
  // Sync Behavior
  "onestream.sync.autoCheckOnOpen": true,
  "onestream.sync.checkInterval": 300000,
  "onestream.sync.showStatusIcons": true,
  "onestream.sync.confirmOverwrite": true,
  
  // Pull Settings
  "onestream.sync.pullOverwritesLocal": false,
  "onestream.sync.createBackupBeforePull": true,
  "onestream.sync.backupLocation": ".onestream/backups",
  "onestream.sync.excludeEncrypted": true,
  
  // Performance
  "onestream.sync.batchSize": 10,
  "onestream.sync.parallelDownloads": 3,
  "onestream.sync.retryAttempts": 3,
  "onestream.sync.retryDelay": 1000,
  "onestream.sync.timeout": 30000
}
```

### Connection Settings (Premium)

```json
{
  // Connection Management
  "onestream.connection.saveCredentials": true,
  "onestream.connection.encryptTokens": true,
  "onestream.connection.tokenWarningDays": 7,
  "onestream.connection.autoRefreshToken": false,
  "onestream.connection.maxConnections": 5,
  
  // Network Settings
  "onestream.connection.timeout": 30000,
  "onestream.connection.retryOnFailure": true,
  "onestream.connection.maxRetries": 3,
  "onestream.connection.proxy": "",
  "onestream.connection.strictSSL": true
}
```

### License Settings

```json
{
  // License Configuration
  "onestream.license.key": "",
  "onestream.license.serverUrl": "https://vscode-license.onpointepm.co",
  "onestream.license.checkOnStartup": true,
  "onestream.license.offlineMode": false,
  "onestream.license.cacheDays": 7
}
```

## Environment Variables

### Core Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ONESTREAM_DEBUG` | Enable debug mode | false |
| `ONESTREAM_LOG_LEVEL` | Log level (error/warn/info/debug) | info |
| `ONESTREAM_HOME` | Extension home directory | ~/.onestream |
| `ONESTREAM_TEMP` | Temporary files location | System temp |

### Network Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ONESTREAM_PROXY` | HTTP proxy URL | None |
| `ONESTREAM_STRICT_SSL` | Enforce SSL certificates | true |
| `ONESTREAM_TIMEOUT` | Network timeout (ms) | 30000 |
| `ONESTREAM_MAX_RETRIES` | Maximum retry attempts | 3 |

### License Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ONESTREAM_LICENSE_KEY` | License key | None |
| `ONESTREAM_LICENSE_SERVER` | License server URL | Default server |
| `ONESTREAM_LICENSE_OFFLINE` | Offline mode | false |

### Development Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ONESTREAM_DEV_MODE` | Development mode | false |
| `ONESTREAM_SKIP_VALIDATION` | Skip XML validation | false |
| `ONESTREAM_MOCK_DATA` | Use mock data | false |
| `ONESTREAM_PERF_MONITORING` | Performance monitoring | false |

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