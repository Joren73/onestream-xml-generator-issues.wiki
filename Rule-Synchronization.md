# Rule Synchronization (Premium Feature)

Rule Synchronization enables one-way synchronization from the OneStream database to your local development environment, keeping your local business rules up-to-date.

📹 **Video Tutorials**:
- [OneStream Code Extension - Sync Rules](https://youtu.be/yUC4N3GIQ9A)
- [OneStream Code Extension - Pull All Rules from OneStream](https://youtu.be/f88r5ycYNHE)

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

Rule Synchronization provides one-way pulling of business rules from OneStream to your local environment. It automatically skips encrypted rules and tracks synchronization status through metadata.

### Key Features
- **One-way sync**: Pull only from OneStream (no push capability)
- **Manual operation**: Sync triggered by user action only
- **Encryption handling**: Automatically skips encrypted rules
- **Progress tracking**: Real-time status updates during sync
- **Conflict handling**: Local files overwritten with database version
- **Metadata tracking**: Stores sync status and timestamps

## Pull Operations

### Pull All Unencrypted Rules

**Command**: `OneStream: Pull All Unencrypted Rules`

Downloads all accessible business rules from the OneStream database.

📹 **Video**: [See demonstration of pulling all rules](https://youtu.be/f88r5ycYNHE)

#### Process Flow
1. Connect to OneStream database via REST API
2. Query BusinessRule table for all rules
3. Filter out encrypted rules (IsEncrypted check)
4. Download rule source code and metadata
5. Organize files by rule type into folders
6. Update local metadata with sync information
7. Display summary with counts

#### What Gets Downloaded
- Business rule source code
- Rule metadata:
  - Rule type (Extender, Finance, Connector, etc.)
  - Access group
  - Maintenance group
  - Last modified timestamp
  - IsGlobal flag
  - Language type

#### What Gets Skipped
- Encrypted rules (IP protected)
- Assembly files (handled via import/export only)
- Non-business rule files
- Rules without read permissions

### Pull Selected Rules

**Command**: `OneStream: Pull Selected Rules from Database`

Download specific rules selected in the OneStream Explorer.

#### Selection Methods
- **Multi-select**: Ctrl/Cmd+Click multiple files
- **Range select**: Shift+Click for range
- **Folder select**: Select entire folder
- **Individual**: Single file selection

#### Process
1. Select rules in OneStream Explorer
2. Right-click → "Pull Selected Rules"
3. Progress notification shows status
4. Summary displays success/failure counts

### Pull Single Rule

**Command**: `OneStream: Pull Rule from Database`

Quick download of a single rule using search interface.

#### Features
- Quick pick dialog with search
- Shows all available rules
- Type-ahead filtering
- Displays rule type and modified date
- Immediate download on selection

## Sync Status Checking

### Check Sync Status

**Command**: `OneStream: Check Sync Status with Database`

Compares local files with database versions to identify differences.

### Status Types

| Status | Description | Action Required |
|--------|-------------|-----------------|
| **In Sync** | Local matches database | None |
| **Out of Sync** | Database has newer version | Pull from database |
| **Local Only** | Exists locally, not in database | Generate XML for upload |
| **Remote Only** | Exists in database, not locally | Pull from database |

### How Status is Determined
- Compares local file hash with database content hash
- Checks last modified timestamps
- Validates against stored metadata
- Identifies missing or extra files

### Status Indicators

#### Visual Indicators
- Icons displayed in tree view when sync is checked
- Status shown in hover tooltips
- Color coding for different states

#### Status Bar
- Shows sync summary when available
- Quick status overview

## Sync Reports

### Generate Sync Report

**Command**: `OneStream: Generate Sync Report`

Creates a detailed Markdown report of synchronization status.

#### Report Contents
```markdown
# Synchronization Status Report
Generated: [Date/Time]
Connection: [Connection Name]
Application: [App Name]

## Summary
- Total Rules: [Count]
- In Sync: [Count] ([Percentage]%)
- Out of Sync: [Count] ([Percentage]%)
- Local Only: [Count] ([Percentage]%)
- Remote Only: [Count] ([Percentage]%)

## Out of Sync Rules
[Table of rules needing sync]

## Local Only Rules
[Table of local-only rules]

## Remote Only Rules
[Table of remote-only rules]
```

#### Export Options
- Markdown format (.md)
- Viewable in VS Code
- Can be shared with team

## Conflict Resolution

### How Conflicts are Handled
- **Simple overwrite**: Local files are replaced with database version
- **No merge**: No automatic merging of changes
- **Backup recommended**: Use Git before pulling

### Detecting Conflicts
Conflicts occur when:
1. Local file has been modified
2. Database version is different
3. Pull operation is initiated

### Resolution Strategy
1. **Before pulling**: Commit local changes to Git
2. **Pull from database**: Overwrites local files
3. **After pulling**: Use Git diff to review changes
4. **Manual merge**: If needed, merge changes manually

### Conflict Prevention
- Pull before making local changes
- Regular sync checks
- Clear communication in teams
- Use Git branches for isolation

## Batch Operations

### Batch Pull
- **Multiple rules**: Pull many rules in single operation
- **All rules**: Pull entire application ruleset
- **Progress tracking**: Shows current rule being processed
- **Status notification**: Updates with progress percentage

### Performance
- Rules processed sequentially
- Network speed dependent
- Large rulesets may take time
- Progress shown throughout

### Batch Summary
After batch operations:
- Total rules processed
- Success count
- Failure count
- Encrypted rules skipped
- Time elapsed

## Configuration

### Settings.json Options

```json
{
  "onestream.autoCheckSyncStatus": false,     // Auto-check on project open
  "onestream.syncCheckInterval": 300000       // Interval in milliseconds
}
```

### Setting Descriptions

| Setting | Default | Description |
|---------|---------|-------------|
| autoCheckSyncStatus | false | Check sync status when opening project |
| syncCheckInterval | 300000 | Milliseconds between automatic sync checks |

## Best Practices

### Development Workflow

#### 1. Start of Day Sync
```
1. Open project
2. Run "Check Sync Status"
3. Review out-of-sync rules
4. Pull all updates
5. Begin development
```

#### 2. Before Making Changes
```
1. Check specific rule status
2. Pull if out of sync
3. Create Git commit
4. Make changes
5. Test locally
```

#### 3. End of Day Process
```
1. Commit all local changes
2. Generate sync report
3. Document any local-only rules
4. Plan next day's sync
```

### Team Collaboration

#### Coordination Strategies
- **Assign rule ownership**: Prevent conflicts
- **Regular sync meetings**: Review changes
- **Use Git branches**: Isolate work
- **Document changes**: Clear commit messages

#### Communication Protocol
```
Before modifying a rule:
1. Check sync status
2. Notify team (if applicable)
3. Pull latest version
4. Make changes
5. Generate XML for testing
```

### Performance Optimization

#### Large Projects (100+ rules)
- Pull by rule type or folder
- Schedule syncs during off-hours
- Use selective pulling
- Monitor network speed

#### Network Considerations
- Ensure stable connection
- Use wired connection if possible
- Avoid VPN if slow
- Consider proximity to server

## Troubleshooting

### Common Issues

#### Pull Fails with "Access Denied"
**Problem**: Cannot pull rules from database

**Solutions**:
- Verify bearer token is valid
- Check OneStream permissions
- Confirm application access
- Ensure rule read permissions

#### Sync Status Shows Everything Out of Sync
**Problem**: All rules marked as out of sync incorrectly

**Solutions**:
- Check connection to correct environment
- Verify application name matches
- Clear metadata cache and retry
- Re-pull all rules to reset

#### Pulled Rules Are Empty
**Problem**: Rules download but have no content

**Solutions**:
- Check if rules are encrypted
- Verify database connection
- Look for null source code in database
- Review error logs for details

#### Sync Takes Too Long
**Problem**: Pull operations are very slow

**Solutions**:
- Check network connectivity
- Pull smaller batches
- Verify server performance
- Consider time of day (server load)

### Error Messages

| Error | Cause | Solution |
|-------|-------|----------|
| "Connection timeout" | Network issues or slow server | Check connection, increase timeout |
| "Rule not found" | Rule deleted or renamed | Remove local file or update name |
| "Encryption error" | Rule is encrypted | Skip encrypted rules (automatic) |
| "Permission denied" | No read access | Request permissions in OneStream |
| "Invalid token" | Bearer token expired | Obtain new token |

### Debug Mode

Enable detailed logging:
- Open VS Code Developer Tools (Help → Toggle Developer Tools)
- Check Console tab for sync operations
- Review Network tab for API calls
- Check Output panel → "OneStream Code Utility"

## Advanced Features

### Metadata Tracking

Sync metadata stored in `.onestream-metadata/`:
- Pull timestamp
- Database version hash
- Local version hash
- Sync status
- Last check time

### Filtering
While not configurable through UI, the sync process:
- Filters by IsEncrypted flag
- Respects OneStream permissions
- Processes by rule type

### Performance Metrics
During sync operations:
- Rules processed count
- Time elapsed
- Current rule name
- Success/failure tracking

## Limitations

- **One-way only**: Cannot push changes to OneStream
- **No merge capability**: Simple overwrite only
- **Encrypted rules**: Cannot access or sync
- **Manual trigger**: No automatic sync
- **No real-time sync**: Pull on demand only
- **Assembly files**: Not handled by sync
- **Network dependent**: Requires stable connection
- **Token expiry**: Manual token renewal required

---

**Related Documentation**
- [Premium Features](Premium-Features) - Overview of premium capabilities
- [Git Integration](Git-Integration) - Version control workflow
- [Configuration Guide](Configuration-Guide) - Sync settings