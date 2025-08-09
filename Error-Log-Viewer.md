# Error Log Viewer (Premium Feature)

The Error Log Viewer provides real-time monitoring and analysis of OneStream errors directly within VS Code/Cursor, enabling developers to quickly identify and resolve issues.

## Table of Contents
- [Overview](#overview)
- [Opening the Error Log Viewer](#opening-the-error-log-viewer)
- [Interface Features](#interface-features)
- [Filtering Options](#filtering-options)
- [Error Details](#error-details)
- [Export Capabilities](#export-capabilities)
- [Configuration Settings](#configuration-settings)
- [Use Cases](#use-cases)
- [Troubleshooting](#troubleshooting)

## Overview

The Error Log Viewer connects directly to OneStream's error logging system, providing:
- Real-time error monitoring
- Advanced filtering capabilities
- Stack trace analysis
- Export functionality
- User-specific error tracking

## Opening the Error Log Viewer

### Access Methods

1. **Command Palette**
   ```
   Ctrl+Shift+P → OneStream: View Error Logs
   ```

2. **Status Bar**
   - Click the error icon in the status bar
   - Shows error count badge when errors present

3. **Keyboard Shortcut**
   - Windows/Linux: `Ctrl+Shift+E`
   - macOS: `Cmd+Shift+E`

4. **OneStream Explorer**
   - Right-click → "View Error Logs"

## Interface Features

### Main Panel Layout

```
┌─────────────────────────────────────────┐
│ Error Log Viewer - [Connection Name]     │
├─────────────────────────────────────────┤
│ Filters: [Username] [Level] [Date Range] │
├─────────────────────────────────────────┤
│ Error List                               │
│ ├── Error 1 - Critical - 12:34:56       │
│ ├── Error 2 - Warning - 12:33:45        │
│ └── Error 3 - Info - 12:32:34           │
├─────────────────────────────────────────┤
│ Error Details Panel                      │
│ Stack Trace, Memory, Source Location     │
└─────────────────────────────────────────┘
```

### Real-time Updates

- **Auto-refresh Mode**: Toggle automatic updates
- **Refresh Interval**: Configurable (30-300 seconds)
- **Manual Refresh**: Click refresh button or F5
- **New Error Notifications**: Visual and audio alerts

## Filtering Options

### User Filter
Filter errors by specific username:
```
Username: [john.doe]
```
- Shows only errors from specified user
- Useful for debugging user-specific issues
- Supports wildcards: `john.*`

### Error Level Filter
Filter by severity level:

| Level | Type | Icon | Description |
|-------|------|------|-------------|
| 0 | Information | ℹ️ | Informational messages |
| 1 | Warning | ⚠️ | Warning conditions |
| 2 | Error | ❌ | Error conditions |
| 3 | Critical | 🔴 | Critical failures |

### Time Range Filter
Select predefined or custom time ranges:
- Last 15 minutes
- Last hour
- Last 24 hours
- Last 7 days
- Custom range (date/time picker)

### Text Search
Search within error messages:
- Full-text search
- Regular expression support
- Case-sensitive option
- Highlight matches

### Application Filter
Filter by OneStream application:
```
Application: [MainApp]
```

## Error Details

### Information Displayed

#### Basic Information
- **Timestamp**: Exact error occurrence time
- **Username**: User who triggered the error
- **Error Level**: Severity (0-3)
- **Application**: OneStream application name
- **Server**: Server where error occurred

#### Extended Details
- **Stack Trace**: Full call stack
- **Memory Usage**: Memory state at error time
- **Source Location**: File and line number
- **Fault Message**: Detailed error description
- **Inner Exceptions**: Nested exception details

### Stack Trace Analysis

```vb
Stack Trace:
  at OneStream.BusinessRule.Extender.Calculate()
    Line 145: Dim result = PerformCalculation()
  at OneStream.Framework.Execute()
    Line 89: rule.Execute(context)
  at OneStream.Core.ProcessRequest()
    Line 234: framework.Process()
```

Features:
- Click to navigate to source code
- Copy stack trace to clipboard
- Collapse/expand trace levels
- Filter by namespace

## Export Capabilities

### Export Formats

1. **CSV Export**
   ```csv
   Timestamp,Level,User,Message,StackTrace
   2024-01-01 12:00,2,john.doe,"Division by zero",at Calculate()...
   ```

2. **JSON Export**
   ```json
   {
     "errors": [
       {
         "timestamp": "2024-01-01T12:00:00Z",
         "level": 2,
         "user": "john.doe",
         "message": "Division by zero",
         "stackTrace": "..."
       }
     ]
   }
   ```

3. **Text Export**
   ```
   === OneStream Error Log Export ===
   Date: 2024-01-01
   Filters: Level >= 2
   
   [12:00:00] ERROR - john.doe
   Division by zero
   Stack: at Calculate()...
   ```

### Export Options
- Select specific columns
- Apply current filters
- Include/exclude stack traces
- Custom delimiter for CSV

## Configuration Settings

### Settings.json Configuration

```json
{
  // Error Log Settings
  "onestream.errorLog.recordLimit": 50,
  "onestream.errorLog.username": "",
  "onestream.errorLog.autoRefresh": false,
  "onestream.errorLog.refreshInterval": 30,
  "onestream.errorLog.showNotifications": true,
  "onestream.errorLog.playSoundOnError": false,
  "onestream.errorLog.errorLevelFilter": 1,
  "onestream.errorLog.dateRangeHours": 24
}
```

### Setting Descriptions

| Setting | Default | Description |
|---------|---------|-------------|
| recordLimit | 50 | Maximum errors to display |
| username | "" | Default username filter |
| autoRefresh | false | Enable auto-refresh |
| refreshInterval | 30 | Seconds between refreshes |
| showNotifications | true | Show error notifications |
| playSoundOnError | false | Audio alert for errors |
| errorLevelFilter | 1 | Minimum level to display |
| dateRangeHours | 24 | Default time range |

## Use Cases

### 1. Development Debugging
Monitor errors during rule development:
- Filter by your username
- Set to auto-refresh
- Watch for immediate feedback

### 2. Production Monitoring
Track production issues:
- Filter Level >= 2 (Errors and Critical)
- Monitor specific applications
- Export daily reports

### 3. User Support
Investigate user-reported issues:
- Filter by affected username
- Search for specific error messages
- Export evidence for tickets

### 4. Performance Analysis
Identify performance bottlenecks:
- Look for timeout errors
- Check memory-related errors
- Analyze patterns over time

### 5. Audit Compliance
Document system errors:
- Regular exports for audit trails
- Critical error tracking
- User activity monitoring

## Troubleshooting

### Common Issues

#### No Errors Displaying
**Problem**: Error viewer shows no results

**Solutions**:
1. Check connection status
2. Verify user permissions for error log access
3. Adjust time range filter
4. Clear all filters and retry

#### Auto-refresh Not Working
**Problem**: Errors don't update automatically

**Solutions**:
1. Verify auto-refresh is enabled
2. Check refresh interval (minimum 30 seconds)
3. Ensure stable connection
4. Restart extension

#### Export Fails
**Problem**: Cannot export error logs

**Solutions**:
1. Check write permissions to export location
2. Verify sufficient disk space
3. Try smaller record limit
4. Export without stack traces

#### Connection Timeout
**Problem**: Error viewer times out loading

**Solutions**:
1. Reduce record limit
2. Narrow time range
3. Check network connectivity
4. Increase timeout in settings

### Performance Tips

1. **Large Error Volumes**
   - Use specific filters to reduce data
   - Lower record limit for faster loading
   - Disable auto-refresh during analysis

2. **Memory Usage**
   - Export and clear old errors regularly
   - Limit stack trace depth in view
   - Close viewer when not needed

3. **Network Optimization**
   - Use longer refresh intervals
   - Filter at server level (username, level)
   - Batch exports for analysis

## Best Practices

### Error Monitoring Workflow

1. **Daily Monitoring**
   ```
   - Open Error Viewer at start of day
   - Filter: Last 24 hours, Level >= 1
   - Review and categorize errors
   - Export critical issues
   ```

2. **Development Testing**
   ```
   - Enable auto-refresh
   - Filter by your username
   - Set Level = 0 for all messages
   - Clear filters after testing
   ```

3. **Production Support**
   ```
   - Filter Level >= 2
   - Monitor specific time windows
   - Export for incident reports
   - Track resolution patterns
   ```

### Filter Strategies

- **Noise Reduction**: Start with Level >= 2, then adjust
- **User Investigation**: Username + specific time range
- **Pattern Analysis**: Text search with regex
- **Performance Issues**: Search for "timeout" or "memory"

---

**Related Documentation**
- [SQL Query Editor](SQL-Query-Editor) - Query error tables directly
- [Troubleshooting](Troubleshooting) - General troubleshooting guide
- [Premium Features](Premium-Features) - Overview of premium capabilities