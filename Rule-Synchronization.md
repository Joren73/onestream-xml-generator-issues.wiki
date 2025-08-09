# Rule Synchronization (Premium Feature)

Rule Synchronization enables bi-directional synchronization between your local development environment and the OneStream database, ensuring your code stays current with production changes.

## Table of Contents
- [Overview](#overview)
- [Pull Operations](#pull-operations)
- [Sync Status Checking](#sync-status-checking)
- [Sync Reports](#sync-reports)
- [Conflict Resolution](#conflict-resolution)
- [Batch Operations](#batch-operations)
- [Configuration](#configuration)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Overview

Rule Synchronization provides:
- Download all unencrypted rules from OneStream
- Check synchronization status between local and database
- Selective rule synchronization
- Conflict detection and resolution
- Batch processing capabilities
- Automatic metadata updates

### Key Features
- **One-way sync**: Pull from OneStream (push via XML export)
- **Encryption respect**: Skips encrypted rules
- **Version tracking**: Monitors modification timestamps
- **Batch processing**: Handle multiple rules efficiently
- **Progress tracking**: Visual feedback during operations

## Pull Operations

### Pull All Unencrypted Rules

**Command**: `OneStream: Pull All Unencrypted Rules`

Downloads all accessible business rules from the OneStream database.

#### Process Flow
1. Connect to OneStream database
2. Query BusinessRule table
3. Filter out encrypted rules
4. Download rule source code
5. Organize by type into folders
6. Create/update local files
7. Update metadata with sync info

#### What Gets Downloaded
- Extensibility Rules (Extenders)
- Finance Rules
- Data Sources (Connectors & Parsers)
- Dashboard Components
- Transformation Rules
- Smart Integration Functions
- Conditional Rules
- Cube View Extenders

#### What Gets Skipped
- Encrypted rules (IP protection)
- System rules (if restricted)
- Rules without read permissions

### Pull Selected Rules

**Command**: `OneStream: Pull Selected Rules from Database`

Download specific rules selected in the OneStream Explorer.

#### Selection Methods
1. **Multi-select**: Ctrl/Cmd+Click multiple files
2. **Range select**: Shift+Click for range
3. **Folder select**: Select entire folder
4. **Search and select**: Filter then select

#### Example Workflow
```
1. Open OneStream Explorer
2. Navigate to /Extender folder
3. Select multiple rules (Ctrl+Click)
4. Right-click → "Pull Selected Rules"
5. Monitor progress bar
6. Review sync results
```

### Pull Single Rule

**Command**: `OneStream: Pull Rule from Database`

Quick download of a single rule using search.

#### Features
- Quick pick dialog with search
- Type-ahead filtering
- Shows rule type and modified date
- Immediate download on selection

#### Search Dialog
```
> Search for rule to pull...
  📄 FinanceCalc (Finance) - Modified: 2024-01-15
  📄 DataConnector (Connector) - Modified: 2024-01-14
  📄 DashboardMain (DashboardExtender) - Modified: 2024-01-13
```

## Sync Status Checking

### Check Sync Status

**Command**: `OneStream: Check Sync Status with Database`

Compares local files with database versions to identify differences.

### Status Types

| Status | Icon | Description | Action Required |
|--------|------|-------------|-----------------|
| In Sync | ✅ | Local matches database | None |
| Out of Sync | ⚠️ | Database has newer version | Pull from database |
| Local Only | ➡️ | Exists locally, not in database | Generate XML to upload |
| Remote Only | ⬅️ | Exists in database, not locally | Pull from database |
| Modified Locally | 📝 | Local changes not in database | Generate XML to upload |
| Conflict | ⚡ | Both modified differently | Manual resolution |

### Status Indicators

#### OneStream Explorer Icons
```
📄 RuleName.vb ✅  // In sync
📄 RuleName.vb ⚠️  // Out of sync
📄 RuleName.vb ➡️  // Local only
📄 RuleName.vb 📝  // Modified locally
```

#### Status Bar Indicator
```
OneStream: 40 ✅ | 5 ⚠️ | 3 ➡️
```
Shows count of rules in each status.

## Sync Reports

### Generate Sync Report

**Command**: `OneStream: Generate Sync Report`

Creates a detailed markdown report of synchronization status.

#### Report Contents

```markdown
# Synchronization Status Report
Generated: 2024-01-15 14:30:00
Connection: Production
Application: MainApp

## Summary
- Total Rules: 50
- In Sync: 40 (80%)
- Out of Sync: 5 (10%)
- Local Only: 3 (6%)
- Remote Only: 2 (4%)

## Out of Sync Rules
| Rule Name | Type | Local Modified | Database Modified | Action |
|-----------|------|----------------|-------------------|--------|
| FinanceCalc | Finance | 2024-01-10 | 2024-01-15 | Pull |
| DataValidation | Extender | 2024-01-12 | 2024-01-14 | Pull |

## Local Only Rules
| Rule Name | Type | Created | Action |
|-----------|------|---------|--------|
| NewFeature | Extender | 2024-01-13 | Push |
| TestRule | Finance | 2024-01-14 | Review |

## Remote Only Rules
| Rule Name | Type | Database Modified | Action |
|-----------|------|-------------------|--------|
| LegacyCalc | Finance | 2024-01-01 | Pull or Ignore |

## Recommendations
1. Pull 5 out-of-sync rules from database
2. Review 3 local-only rules for upload
3. Decide on 2 remote-only rules
```

### Export Options
- Markdown (.md)
- CSV (.csv)
- JSON (.json)
- HTML (.html)

## Conflict Resolution

### Detecting Conflicts

Conflicts occur when:
1. Local file modified after last pull
2. Database version also modified
3. Changes are different

### Resolution Strategies

#### 1. Database Wins (Recommended)
```
1. Pull from database (overwrites local)
2. Reapply local changes if needed
3. Generate XML and upload
```

#### 2. Local Wins
```
1. Keep local version
2. Generate XML
3. Upload to OneStream (overwrites database)
```

#### 3. Manual Merge
```
1. Pull database version to temp file
2. Compare using diff tool
3. Manually merge changes
4. Upload merged version
```

### Conflict Prevention
- Pull before making changes
- Regular sync checks
- Clear communication in teams
- Use comments for tracking

## Batch Operations

### Batch Pull

Pull multiple rules efficiently:

```javascript
// Settings for batch operations
{
  "onestream.sync.batchSize": 10,
  "onestream.sync.parallelDownloads": 3,
  "onestream.sync.retryAttempts": 3
}
```

### Progress Tracking

During batch operations:
```
Pulling Rules: [████████░░] 80% (40/50)
Current: FinanceCalc.vb
Elapsed: 00:01:23
Remaining: ~00:00:20
```

### Batch Filters

Pull rules matching criteria:
- By type: "Pull all Finance rules"
- By date: "Pull rules modified after date"
- By pattern: "Pull rules matching 'Calc*'"
- By user: "Pull rules modified by user"

## Configuration

### Settings.json Options

```json
{
  // Sync Settings
  "onestream.sync.autoCheckOnOpen": true,
  "onestream.sync.checkInterval": 300000,
  "onestream.sync.showStatusIcons": true,
  "onestream.sync.pullOverwritesLocal": false,
  "onestream.sync.createBackupBeforePull": true,
  "onestream.sync.excludeEncrypted": true,
  "onestream.sync.batchSize": 10,
  "onestream.sync.parallelDownloads": 3,
  "onestream.sync.retryAttempts": 3,
  "onestream.sync.timeout": 30000
}
```

### Setting Descriptions

| Setting | Default | Description |
|---------|---------|-------------|
| autoCheckOnOpen | true | Check sync status when opening project |
| checkInterval | 300000 | Ms between automatic sync checks |
| showStatusIcons | true | Display sync status icons in explorer |
| pullOverwritesLocal | false | Pull overwrites without confirmation |
| createBackupBeforePull | true | Backup files before pulling |
| excludeEncrypted | true | Skip encrypted rules |
| batchSize | 10 | Rules per batch |
| parallelDownloads | 3 | Concurrent downloads |
| retryAttempts | 3 | Retry failed downloads |
| timeout | 30000 | Download timeout (ms) |

## Best Practices

### Development Workflow

#### 1. Start of Day Sync
```
1. Open project
2. Run "Check Sync Status"
3. Pull any out-of-sync rules
4. Review sync report
5. Begin development
```

#### 2. Before Making Changes
```
1. Check specific rule status
2. Pull if out of sync
3. Create local backup
4. Make changes
5. Test locally
```

#### 3. End of Day Process
```
1. Generate sync report
2. Document local changes
3. Generate XML for upload
4. Commit to Git
5. Note items for tomorrow
```

### Team Collaboration

#### Shared Development
1. **Assign rule ownership**: Prevent conflicts
2. **Regular sync meetings**: Review changes
3. **Use branch strategy**: Feature branches
4. **Document changes**: Clear comments

#### Communication Protocol
```
Before modifying a rule:
1. Check sync status
2. Notify team via Slack/Teams
3. Pull latest version
4. Make changes
5. Upload and notify completion
```

### Performance Optimization

#### Large Projects (100+ rules)
1. Use filters for selective sync
2. Sync by folder/type
3. Schedule sync during off-hours
4. Increase batch size
5. Use parallel downloads

#### Slow Networks
1. Reduce batch size
2. Increase timeout values
3. Sync critical rules first
4. Use local caching
5. Consider VPN optimization

## Troubleshooting

### Common Issues

#### Pull Fails with "Access Denied"
**Solutions**:
1. Verify OneStream permissions
2. Check bearer token validity
3. Confirm application access
4. Review rule-level security

#### Sync Status Shows Everything Out of Sync
**Solutions**:
1. Check timezone settings
2. Verify connection to correct environment
3. Clear metadata cache
4. Re-pull all rules

#### Pulled Rules Are Empty
**Solutions**:
1. Check if rules are encrypted
2. Verify database connection
3. Check for null source code
4. Review error logs

#### Sync Takes Too Long
**Solutions**:
1. Reduce batch size
2. Filter specific rules
3. Check network performance
4. Increase timeout settings

### Error Messages

| Error | Cause | Solution |
|-------|-------|----------|
| "Connection timeout" | Network issues | Check connection, increase timeout |
| "Rule not found" | Rule deleted/renamed | Remove local file or rename |
| "Encryption error" | Rule is encrypted | Skip encrypted rules |
| "Permission denied" | No read access | Request permissions |
| "Version mismatch" | OneStream version issue | Update extension |

### Debug Mode

Enable detailed logging:
```json
{
  "onestream.sync.debug": true,
  "onestream.sync.logLevel": "verbose"
}
```

View sync logs:
1. Open Output panel
2. Select "OneStream Sync" channel
3. Review detailed operation logs

## Advanced Features

### Custom Sync Filters

Create custom filters in settings:
```json
{
  "onestream.sync.customFilters": [
    {
      "name": "My Rules",
      "type": ["Extender", "Finance"],
      "pattern": "Calc*",
      "modifiedAfter": "2024-01-01"
    }
  ]
}
```

### Sync Hooks

Execute commands before/after sync:
```json
{
  "onestream.sync.hooks": {
    "beforePull": "git stash",
    "afterPull": "git stash pop",
    "onConflict": "code --diff {local} {remote}"
  }
}
```

### Metadata Tracking

Sync metadata stored in `.onestream-metadata/sync.json`:
```json
{
  "lastSync": "2024-01-15T14:30:00Z",
  "rules": {
    "RuleName": {
      "lastPulled": "2024-01-15T14:30:00Z",
      "databaseVersion": "2024-01-15T10:00:00Z",
      "localVersion": "2024-01-15T14:30:00Z",
      "syncStatus": "inSync",
      "checksum": "abc123..."
    }
  }
}
```

---

**Related Documentation**
- [Premium Features](Premium-Features) - Overview of premium capabilities
- [Connection Management](Premium-Features#connection-management) - Setup connections
- [Git Integration](Git-Integration) - Version control workflow