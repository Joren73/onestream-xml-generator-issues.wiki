# Error Log Viewer (Premium Feature)

The Error Log Viewer provides historical error monitoring and analysis by querying the OneStream ErrorLog table directly within VS Code/Cursor.

📹 **Video Tutorial**: [OneStream Code Extension - Log Viewer](https://youtu.be/l6od7qNkulU)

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

The Error Log Viewer fetches error data from the OneStream Framework database ErrorLog table via REST API SQL queries. It provides historical error analysis with powerful filtering and export capabilities.

### Key Features
- Query historical error logs from OneStream ErrorLog table
- Filter by username, error level, time range, and text
- View detailed error information including stack traces
- Export logs to TXT or CSV format
- Optional auto-refresh for near real-time monitoring
- Configurable record limits (1-100 records)

### Data Source
- **Database**: OneStream Framework database
- **Table**: ErrorLog
- **Access Method**: REST API SQL query
- **Data Type**: Historical (not real-time streaming)

## Opening the Error Log Viewer

### Access Methods

1. **Command Palette**
   ```
   Ctrl+Shift+P → OneStream: View Error Logs
   ```

2. **Status Bar**
   - Click the error icon in the status bar (if visible)

3. **Keyboard Shortcut**
   - Windows/Linux: `Ctrl+Shift+E` (if configured)
   - macOS: `Cmd+Shift+E` (if configured)

## Interface Features

### Main Panel Layout

The Error Log Viewer displays in a webview panel with:
- **Filter controls** at the top
- **Error list** in the main area
- **Detail view** for selected errors
- **Export buttons** in the toolbar
- **Refresh controls** for updating the view

### Refresh Options

- **Manual Refresh**: Click refresh button to update
- **Auto-Refresh**: Enable in settings (default: off)
- **Refresh Interval**: Configurable, minimum 30 seconds
- **Status Indicator**: Shows last refresh time

## Filtering Options

### User Filter
- **Type**: Exact match on username
- **Usage**: Enter username in filter field
- **Application**: Automatically filtered by current connection's application

### Error Level Filter

| Level | Type | Description |
|-------|------|-------------|
| 0 | Information | Informational messages |
| 1 | Warning | Warning conditions |
| 2 | Error | Error conditions |
| 3 | Critical | Critical failures |

### Time Range Filter

Available predefined ranges:
- Last hour
- Last 24 hours
- Last 7 days
- Last 30 days
- All available data

### Text Search
- **Scope**: Searches across all error fields
- **Type**: Simple text match (not regex)
- **Fields Searched**: Description and all visible fields

### Application Filter
- **Automatic**: Based on current connection
- **Not user-configurable**: Tied to connection's application

## Error Details

### Information Displayed

#### Basic Information
- **Error Time**: Timestamp of error occurrence
- **Error Level**: Severity (0-3)
- **Description**: Error message text
- **Application Name**: OneStream application
- **Username**: User who triggered the error
- **Server Name**: OneStream server

#### Extended Details
- **Stack Trace**: Available in XML data field
- **Memory Usage**: Memory state at error time
- **Fault Message**: Detailed error description
- **XML Data**: Complete error details in XML format

### Stack Trace Analysis

Stack traces are embedded in the XML data field and can be:
- Viewed in the detail panel
- Copied to clipboard for analysis
- Exported with full error data

## Export Capabilities

### Export Formats

| Format | Extension | Description |
|--------|-----------|-------------|
| **Text** | .txt | Plain text format for reading |
| **CSV** | .csv | Comma-separated for Excel analysis |

### Export Process
1. Apply desired filters
2. Click export button
3. Choose format (TXT or CSV)
4. Select save location
5. Filtered results are exported

### Export Features
- Respects current filters
- Includes all visible fields
- Handles special characters properly
- Preserves error details and stack traces

## Configuration Settings

### Available Settings

```json
{
  "onestream.errorLog.recordLimit": 10,      // 1-100 records
  "onestream.errorLog.username": "",         // Default username filter
  "onestream.errorLog.autoRefresh": false,   // Enable auto-refresh
  "onestream.errorLog.refreshInterval": 30   // Seconds between refresh
}
```

### Setting Descriptions

| Setting | Default | Range | Description |
|---------|---------|-------|-------------|
| recordLimit | 10 | 1-100 | Maximum errors to display |
| username | "" | Any string | Default username filter |
| autoRefresh | false | true/false | Enable automatic refresh |
| refreshInterval | 30 | 30+ seconds | Time between auto-refreshes |

## Use Cases

### 1. Development Debugging
Monitor errors during rule development:
- Filter by your username
- Set time range to "Last hour"
- Enable auto-refresh during testing
- Watch for errors as you test rules

### 2. Production Monitoring
Track production issues:
- Filter Level >= 2 (Errors and Critical)
- Set appropriate time range
- Export daily reports for analysis
- Monitor specific applications

### 3. User Support
Investigate user-reported issues:
- Filter by affected username
- Search for specific error text
- Review stack traces for root cause
- Export evidence for tickets

### 4. Audit and Compliance
Document system errors:
- Regular exports for audit trails
- Track critical errors over time
- Monitor error patterns
- Generate compliance reports

## Troubleshooting

### Common Issues

#### No Errors Displaying
**Problem**: Error viewer shows no results when errors expected

**Solutions**:
- Check connection to Framework database (not Application)
- Verify bearer token has permissions to query ErrorLog table
- Adjust time range filter to wider period
- Clear username filter if too restrictive
- Increase record limit in settings

#### Auto-refresh Not Working
**Problem**: Errors don't update automatically

**Solutions**:
- Verify auto-refresh is enabled in settings
- Check refresh interval is at least 30 seconds
- Ensure stable connection to OneStream
- Manual refresh to test connection

#### Export Fails
**Problem**: Cannot export error logs

**Solutions**:
- Check write permissions to selected location
- Verify sufficient disk space
- Try smaller record limit if very large
- Ensure no file locks on existing export

#### Connection Timeout
**Problem**: Error viewer times out loading

**Solutions**:
- Reduce record limit (try 10-25 records)
- Narrow time range filter
- Check network connectivity
- Verify OneStream server responsiveness

### Performance Tips

1. **Large Error Volumes**
   - Use specific filters to reduce data
   - Lower record limit for faster loading (10-25 optimal)
   - Disable auto-refresh during analysis
   - Export data for offline analysis

2. **Memory Usage**
   - Limit records to 50 or less for smooth performance
   - Close viewer when not actively monitoring
   - Clear filters to reset data

3. **Network Optimization**
   - Use longer refresh intervals (60+ seconds)
   - Filter at server level (username, level)
   - Avoid "All data" time range

## Best Practices

### Error Monitoring Workflow

1. **Daily Monitoring**
   - Set record limit to 25
   - Filter: Last 24 hours, Level >= 1
   - Review and categorize errors
   - Export critical issues

2. **Development Testing**
   - Filter by your username
   - Set Level = 0 for all messages
   - Enable auto-refresh (60 seconds)
   - Clear filters after testing

3. **Production Support**
   - Filter Level >= 2 (Errors only)
   - Use specific time windows
   - Export for incident reports
   - Track resolution patterns

### Filter Strategies

- **Noise Reduction**: Start with Level >= 2, then adjust
- **User Investigation**: Username + specific time range
- **Pattern Analysis**: Text search for common errors
- **Performance Issues**: Search for "timeout" or "memory"

## Limitations

- **Maximum 100 records**: Hard limit for performance
- **No real-time streaming**: Queries historical data only
- **No push notifications**: Manual or auto-refresh required
- **Framework database only**: Application logs not accessible
- **No custom alerts**: No notification configuration

---

**Related Documentation**
- [SQL Query Editor](SQL-Query-Editor) - Query ErrorLog table directly
- [Premium Features](Premium-Features) - Overview of premium capabilities
- [Configuration Guide](Configuration-Guide) - Error log settings