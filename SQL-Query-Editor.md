# SQL Query Editor (Premium Feature)

The SQL Query Editor enables direct database access to OneStream, allowing developers to execute queries, analyze data, and troubleshoot issues without leaving VS Code.

## Table of Contents
- [Opening the Editor](#opening-the-editor)
- [Editor Features](#editor-features)
- [Database Connections](#database-connections)
- [Writing Queries](#writing-queries)
- [Query Examples](#query-examples)
- [Export Options](#export-options)
- [Performance Tips](#performance-tips)
- [Limitations](#limitations)

## Opening the Editor

### Access Methods
1. **Command Palette**
   ```
   Ctrl+Shift+P → OneStream: Open SQL Query Editor
   ```

2. **Keyboard Shortcut**
   - Windows/Linux: `Ctrl+Shift+Q`
   - macOS: `Cmd+Shift+Q`

3. **Status Bar**
   - Click SQL icon in status bar

4. **Context Menu**
   - Right-click in editor → "Open SQL Query Editor"

## Editor Features

### IntelliSense Support

The editor provides intelligent code completion for:

#### Table Names
- Automatic suggestion of OneStream tables
- Framework and application tables
- Custom table detection

#### Column Names
- Context-aware column suggestions
- Data type information
- Primary key indicators

#### SQL Functions
- OneStream-specific functions
- Standard SQL functions
- Aggregate functions

### Syntax Highlighting

Full SQL syntax highlighting with:
- Keywords in blue
- Strings in red
- Comments in green
- Functions in purple
- Numbers in orange

### Multiple Result Sets

Handle multiple query results:
- Tabbed result view
- Independent result sets
- Switch between results
- Export individual sets

### Query History

Access previously executed queries:
- Last 50 queries saved
- Search history
- Quick re-execute
- Edit and run

## Database Connections

### Available Databases

| Database | Description | Tables | Access |
|----------|-------------|--------|--------|
| Framework | System database | System tables, Users, Security | Read-only |
| Application | App database | Business rules, Data, Members | Read-only |
| Stage | Staging area | Import tables, Temp data | Read/Write* |
| External | Custom DBs | User-defined | Configured |

*Based on user permissions

### Connection String

Automatically configured from your OneStream connection:
```sql
-- Connection established to:
-- Server: your-onestream-server
-- Database: OneStream_AppName
-- Authentication: Bearer token
```

## Writing Queries

### Basic Query Structure

```sql
-- Simple SELECT query
SELECT 
    Name,
    BusinessRuleType,
    TimeModified
FROM BusinessRule
WHERE IsEncrypted = 0
ORDER BY TimeModified DESC
```

### Using Table Hints

```sql
-- Use NOLOCK for read operations
SELECT * 
FROM ErrorLog WITH (NOLOCK)
WHERE ErrorTime > DATEADD(hour, -1, GETDATE())
```

### Joining Tables

```sql
-- Join multiple tables
SELECT 
    br.Name AS RuleName,
    br.BusinessRuleType,
    u.UserName AS ModifiedBy,
    br.TimeModified
FROM BusinessRule br WITH (NOLOCK)
INNER JOIN Users u WITH (NOLOCK) 
    ON br.ModifiedByUserID = u.UserID
WHERE br.IsEncrypted = 0
```

## Query Examples

### Business Rules Queries

#### List All Business Rules
```sql
SELECT 
    Name,
    BusinessRuleType,
    CASE 
        WHEN IsEncrypted = 1 THEN 'Encrypted'
        ELSE 'Unencrypted'
    END AS EncryptionStatus,
    TimeModified,
    ModifiedByUserName
FROM BusinessRule
ORDER BY BusinessRuleType, Name
```

#### Find Recently Modified Rules
```sql
SELECT TOP 20
    Name,
    BusinessRuleType,
    TimeModified,
    ModifiedByUserName
FROM BusinessRule
WHERE TimeModified > DATEADD(day, -7, GETDATE())
ORDER BY TimeModified DESC
```

#### Search Rule Content
```sql
SELECT 
    Name,
    BusinessRuleType
FROM BusinessRule
WHERE SourceCode LIKE '%SearchTerm%'
    AND IsEncrypted = 0
```

### Error Log Queries

#### Recent Errors Summary
```sql
SELECT 
    CONVERT(DATE, ErrorTime) as ErrorDate,
    COUNT(*) as ErrorCount,
    COUNT(DISTINCT UserName) as UsersAffected
FROM ErrorLog WITH (NOLOCK)
WHERE ErrorTime > DATEADD(day, -30, GETDATE())
GROUP BY CONVERT(DATE, ErrorTime)
ORDER BY ErrorDate DESC
```

#### User Error Analysis
```sql
SELECT 
    UserName,
    ErrorLevel,
    COUNT(*) as ErrorCount,
    MAX(ErrorTime) as LastError
FROM ErrorLog WITH (NOLOCK)
WHERE ErrorTime > DATEADD(day, -7, GETDATE())
GROUP BY UserName, ErrorLevel
HAVING COUNT(*) > 5
ORDER BY ErrorCount DESC
```

#### Critical Errors Detail
```sql
SELECT TOP 50
    ErrorTime,
    UserName,
    ErrorLevel,
    ErrorMessage,
    StackTrace
FROM ErrorLog WITH (NOLOCK)
WHERE ErrorLevel = 3  -- Critical
    AND ErrorTime > DATEADD(hour, -24, GETDATE())
ORDER BY ErrorTime DESC
```

### Performance Queries

#### Long Running Processes
```sql
SELECT 
    ProcessName,
    StartTime,
    EndTime,
    DATEDIFF(second, StartTime, EndTime) as DurationSeconds,
    UserName,
    Status
FROM ProcessLog
WHERE StartTime > DATEADD(day, -1, GETDATE())
    AND DATEDIFF(second, StartTime, EndTime) > 60
ORDER BY DurationSeconds DESC
```

#### Database Size Analysis
```sql
SELECT 
    t.name AS TableName,
    p.rows AS RowCount,
    SUM(a.total_pages) * 8 AS TotalSpaceKB,
    SUM(a.used_pages) * 8 AS UsedSpaceKB
FROM sys.tables t
INNER JOIN sys.indexes i ON t.object_id = i.object_id
INNER JOIN sys.partitions p ON i.object_id = p.object_id 
    AND i.index_id = p.index_id
INNER JOIN sys.allocation_units a ON p.partition_id = a.container_id
WHERE t.is_ms_shipped = 0
GROUP BY t.name, p.rows
ORDER BY TotalSpaceKB DESC
```

### Data Queries

#### Member Information
```sql
SELECT 
    MemberName,
    DimensionName,
    ParentMemberName,
    MemberDescription,
    IsActive
FROM Members
WHERE DimensionName = 'Account'
    AND IsActive = 1
ORDER BY MemberName
```

#### Workflow Status
```sql
SELECT 
    WorkflowName,
    PeriodName,
    EntityName,
    Status,
    LastModifiedTime,
    LastModifiedBy
FROM WorkflowStatus
WHERE PeriodName = '2024M01'
ORDER BY EntityName
```

## Export Options

### Available Formats

| Format | Extension | Use Case |
|--------|-----------|----------|
| CSV | .csv | Excel analysis |
| Excel | .xlsx | Formatted reports |
| JSON | .json | API integration |
| HTML | .html | Web reports |
| Markdown | .md | Documentation |

### Export Process

1. Execute query
2. Click "Export" button
3. Choose format
4. Select location
5. File created

### Export Settings

```json
{
  "onestream.sql.export.includeHeaders": true,
  "onestream.sql.export.dateFormat": "yyyy-MM-dd",
  "onestream.sql.export.nullValue": "NULL",
  "onestream.sql.export.delimiter": ","
}
```

## Performance Tips

### Query Optimization

1. **Always use NOLOCK**
   ```sql
   SELECT * FROM LargeTable WITH (NOLOCK)
   ```

2. **Limit result sets**
   ```sql
   SELECT TOP 1000 * FROM Table
   ```

3. **Use specific columns**
   ```sql
   -- Good
   SELECT Col1, Col2 FROM Table
   
   -- Avoid
   SELECT * FROM Table
   ```

4. **Add time filters**
   ```sql
   WHERE DateColumn > DATEADD(day, -30, GETDATE())
   ```

5. **Use indexes**
   ```sql
   WHERE IndexedColumn = 'Value'
   ```

### Timeout Settings

Configure timeouts in settings:
```json
{
  "onestream.sql.queryTimeout": 120,  // seconds
  "onestream.sql.connectionTimeout": 30
}
```

## Limitations

### OneStream SQL Constraints

#### Not Supported
- ❌ `PRINT` statements
- ❌ `GO` batch separator
- ❌ `USE` database switching
- ❌ DDL operations (CREATE, ALTER, DROP)
- ❌ System stored procedures
- ❌ Cross-database queries

#### Supported
- ✅ SELECT queries
- ✅ WITH (NOLOCK) hints
- ✅ Temporary tables (#temp)
- ✅ Common Table Expressions (CTEs)
- ✅ Window functions
- ✅ JSON operations

### Query Limits

| Limit | Default | Maximum | Configurable |
|-------|---------|---------|--------------|
| Timeout | 120 sec | 600 sec | Yes |
| Row limit | 10,000 | 100,000 | Yes |
| Result sets | 10 | 50 | Yes |
| Query size | 1 MB | 10 MB | No |

### Security Restrictions

- Read-only access by default
- No system table modifications
- Audit trail for all queries
- Token-based authentication only

## Troubleshooting

### Common Issues

#### Query Timeout
```
Error: Query execution timeout
Solution: Optimize query or increase timeout
```

#### Permission Denied
```
Error: SELECT permission denied
Solution: Check user permissions in OneStream
```

#### Invalid Object
```
Error: Invalid object name 'TableName'
Solution: Verify table exists and spelling
```

### Debug Mode

Enable SQL debug logging:
```json
{
  "onestream.sql.debug": true,
  "onestream.sql.logQueries": true
}
```

View logs: Output panel → "OneStream SQL"

---

**Need help?** Check [Troubleshooting](Troubleshooting) or [FAQ](FAQ)