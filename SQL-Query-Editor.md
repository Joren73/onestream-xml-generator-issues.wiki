# SQL Query Editor (Premium Feature)

The SQL Query Editor enables direct database access to OneStream for executing queries and analyzing data without leaving VS Code/Cursor.

📹 **Video Tutorial**: [OneStream Code Extension - SQL Editor](https://youtu.be/pCeoIKihYvA)

## Table of Contents
- [Overview](#overview)
- [Opening the Editor](#opening-the-editor)
- [Editor Features](#editor-features)
- [Database Connections](#database-connections)
- [Writing Queries](#writing-queries)
- [Query Examples](#query-examples)
- [Export Options](#export-options)
- [Performance Tips](#performance-tips)
- [Limitations](#limitations)

## Overview

The SQL Query Editor provides a powerful interface for querying OneStream databases directly from your development environment. It features SQL syntax highlighting, IntelliSense for table names, query history, and multiple export formats.

**⚠️ IMPORTANT**: The SQL Query Editor requires the [OCE Assembly](OCE-Assembly-Setup) to be imported into your OneStream application. Without it, SQL features will not work.

### Key Features
- Direct connection to OneStream Framework and Application databases
- SQL IntelliSense auto-completion for table names
- Query history with connection-specific filtering
- Multiple result set support
- Export to CSV, Excel, JSON, or clipboard
- Configurable timeout and result limits

## Opening the Editor

### Access Methods

1. **Command Palette**
   ```
   Ctrl+Shift+P → OneStream: Open SQL Query Editor
   ```

2. **Keyboard Shortcut**
   - Windows/Linux: `Ctrl+Shift+Q`
   - macOS: `Cmd+Shift+Q`

3. **Toolbar Button**
   - Click the SQL icon in the editor toolbar

## Editor Features

### Interface Layout
- **Webview panel** with Monaco editor
- **Split view**: Query editor on top, results on bottom
- **Connection selector** dropdown for switching between connections
- **Execute button** and keyboard shortcuts for running queries

### IntelliSense Support
- **Table name auto-completion**: Fetches schema from connected database
- **SQL syntax highlighting**: Full syntax coloring for SQL keywords
- **Schema caching**: Improves performance for repeated queries

### Query History
- **Automatic saving**: All executed queries are saved locally
- **Connection filtering**: View history specific to each connection
- **Quick re-run**: Select and execute previous queries
- **Searchable**: Filter history by query content

### Multiple Result Sets
- Displays multiple result grids for batch queries
- Each result set in separate tab
- Independent scrolling and export for each set

## Database Connections

### Available Databases

| Database | Description | Access Level |
|----------|-------------|--------------|
| Framework Database | OneStream system database | Based on user permissions |
| Application Database | Application-specific data | Based on user permissions |
| External Databases | If configured in OneStream | Based on configuration |

### Connection Configuration

Connections are configured via the Connection Management panel with these settings:
- **Framework Connection**: Toggle with `isFrameworkConnection` flag
- **Database Selection**: Automatic based on connection type
- **Permissions**: Inherited from OneStream user account

### Authentication

- **Bearer Token Required**: Must be obtained from OneStream
- **Token Storage**: Encrypted locally in `.onestream-metadata/connections.json`
- **Authorization Header**: Sent as `Bearer [token]` with each request

## Writing Queries

### SQL Constraints

**Important OneStream SQL Limitations:**
- ❌ **NO PRINT statements** - Not supported by OneStream API
- ❌ **NO GO statements** - Cannot use batch separators
- ✅ **All output via SELECT** - Results must be returned as datasets

### Supported Operations

| Operation | Support | Notes |
|-----------|---------|-------|
| SELECT | ✅ Full | Complete support with all clauses |
| INSERT | ✅ With permissions | Requires write access |
| UPDATE | ✅ With permissions | Requires write access |
| DELETE | ✅ With permissions | Requires write access |
| EXECUTE | ✅ Stored procedures | Can execute OneStream procedures |

### Query Limits

- **Timeout**: Default 120 seconds (configurable 30-600 seconds)
- **Max Rows**: Default 1000 (configurable via settings)
- **Result Size**: Limited by available memory

## Query Examples

### Basic Queries

```sql
-- Get recent business rules
SELECT TOP 100 
    Name, 
    BusinessRuleType, 
    TimeModified,
    IsEncrypted
FROM BusinessRule
WHERE TimeModified > DATEADD(day, -7, GETDATE())
ORDER BY TimeModified DESC

-- Check user permissions
SELECT 
    u.UserName,
    sg.Name as SecurityGroup,
    r.Name as Role
FROM SecUser u
    JOIN SecUserGroup ug ON u.UniqueID = ug.UserID
    JOIN SecGroup sg ON ug.GroupID = sg.UniqueID
    JOIN SecGroupRole gr ON sg.UniqueID = gr.GroupID
    JOIN SecRole r ON gr.RoleID = r.UniqueID
WHERE u.UserName = 'current_user'

-- Error log analysis
SELECT TOP 50
    ErrorTime,
    ErrorLevel,
    Description,
    UserName,
    ApplicationName
FROM ErrorLog
WHERE ErrorLevel >= 2  -- Errors and Critical only
    AND ErrorTime > DATEADD(hour, -24, GETDATE())
ORDER BY ErrorTime DESC
```

### OneStream-Specific Queries

```sql
-- Get workflow status
SELECT 
    w.Name as WorkflowName,
    wp.Name as ProfileName,
    ws.Status,
    ws.LastExecutedTime
FROM WorkflowProfile wp
    JOIN Workflow w ON wp.WorkflowID = w.UniqueID
    JOIN WorkflowStatus ws ON wp.UniqueID = ws.ProfileID
ORDER BY ws.LastExecutedTime DESC

-- Check data loads
SELECT TOP 100
    SourceName,
    LoadTime,
    RecordCount,
    Status,
    ErrorMessage
FROM DataLoadAudit
ORDER BY LoadTime DESC
```

## Export Options

### Available Formats

| Format | Description | Use Case |
|--------|-------------|----------|
| **CSV** | Comma-separated values | Excel, data analysis |
| **Excel** | Native Excel format | Formatted reports |
| **JSON** | JavaScript Object Notation | API integration |
| **Clipboard** | Copy to clipboard | Quick paste elsewhere |

### Export Process
1. Execute your query
2. Click the export button in results panel
3. Choose format
4. Select save location (except clipboard)

### Export Features
- Includes column headers
- Handles special characters and escaping
- Preserves data types where possible
- Exports all rows (not just visible)

## Performance Tips

### Query Optimization
- **Use TOP clause** to limit results during development
- **Add WHERE clauses** to filter data at source
- **Create indexes** in OneStream for frequently queried columns
- **Avoid SELECT *** - specify needed columns only

### Timeout Settings
```json
{
  "onestream.sql.queryExecutionTimeout": 300,  // 5 minutes for complex queries
  "onestream.sql.schemaLoadTimeout": 60        // 1 minute for schema
}
```

### Large Result Sets
- Increase max rows setting for data exports
- Use pagination with OFFSET/FETCH for very large datasets
- Consider exporting to file rather than displaying in grid

## Limitations

### Technical Limitations
- **No PRINT statements**: Use SELECT to output messages
- **No GO statements**: Execute queries individually
- **IntelliSense**: Limited to table names (not columns)
- **Max rows**: Configurable but limited by memory
- **Timeout**: Maximum 600 seconds (10 minutes)

### Functional Limitations
- **One-way sync**: Cannot push schema changes to OneStream
- **No query designer**: Text-based queries only
- **No stored procedure creation**: Execute only
- **No transaction control**: Auto-commit mode

## Troubleshooting

### Common Issues

#### Query Timeout
**Problem**: Query exceeds timeout limit
**Solution**: 
- Increase timeout in settings
- Optimize query with better WHERE clauses
- Add appropriate indexes in OneStream

#### Connection Failed
**Problem**: Cannot connect to database
**Solution**:
- Verify bearer token is valid
- Check network connectivity
- Confirm OneStream server URL
- Ensure application name is correct

#### No IntelliSense
**Problem**: Table names not appearing
**Solution**:
- Wait for schema to load (see status bar)
- Check connection has appropriate permissions
- Try refreshing schema (reconnect)

#### Empty Results
**Problem**: Query returns no data when data expected
**Solution**:
- Check WHERE clause conditions
- Verify database context (Framework vs Application)
- Confirm data exists in target tables
- Check user permissions for data access

---

**Related Documentation**
- [Premium Features](Premium-Features) - Overview of premium capabilities
- [Connection Management](Premium-Features#connection-management) - Setup connections
- [Configuration Guide](Configuration-Guide) - SQL settings reference