# Troubleshooting Guide

This guide helps resolve common issues with the OneStream Code Utility extension.

## Table of Contents
- [Installation Issues](#installation-issues)
- [Connection Problems](#connection-problems)
- [Import/Export Issues](#importexport-issues)
- [SQL Editor Problems](#sql-editor-problems)
- [Performance Issues](#performance-issues)
- [Extension Errors](#extension-errors)
- [Debug Mode](#debug-mode)

## Installation Issues

### Extension Not Installing

**Problem**: Extension fails to install from marketplace

**Solutions**:
1. **Check VS Code Version**
   ```
   Help → About
   Ensure version 1.60.0 or higher
   ```

2. **Clear Extension Cache**
   ```bash
   # Windows
   %USERPROFILE%\.vscode\extensions
   
   # macOS/Linux
   ~/.vscode/extensions
   
   Delete any onestream-related folders
   ```

3. **Manual Installation**
   - Download VSIX from marketplace
   - Install via Command Palette
   - See [Installation Guide](Installation-Setup#method-3-manual-installation-vsix-file)

### Extension Not Visible After Installation

**Problem**: Installed but OneStream icon missing

**Solutions**:
1. **Enable in Activity Bar**
   - Right-click Activity Bar
   - Check "OneStream"
   
2. **Reload Window**
   ```
   Command Palette → Developer: Reload Window
   ```

3. **Check Extension Status**
   ```
   Extensions → Search "OneStream"
   Ensure enabled (not disabled)
   ```

### Commands Not Available

**Problem**: OneStream commands not in Command Palette

**Solutions**:
1. **Verify Installation**
   ```
   Extensions → Installed → OneStream Code Utility
   Should show "Enabled"
   ```

2. **Check Activation**
   - Open any .vb, .cs, or .sql file
   - Extension activates on first use

3. **Force Activation**
   ```
   Command Palette → OneStream: Setup Folder Structure
   This forces extension activation
   ```

## Connection Problems

### Failed to Connect to OneStream

**Problem**: Connection test fails

**Solutions**:
1. **Verify URL Format**
   ```
   Correct: https://your-server.com
   Wrong: https://your-server.com/OneStream
   Wrong: your-server.com (missing https)
   ```

2. **Check Bearer Token**
   - Token may be expired
   - Get fresh token from browser
   - See [Getting Bearer Token](Premium-Features#obtaining-bearer-token)

3. **Network Issues**
   - Check firewall settings
   - Verify HTTPS access
   - Test in browser first

4. **Application Name**
   - Must match exactly (case-sensitive)
   - No spaces before/after
   - Check in OneStream UI

### Token Expired

**Problem**: "Authentication failed" after working previously

**Solution**:
1. Open OneStream in browser
2. Login again
3. Get new bearer token
4. Update connection in extension

### Connection Timeout

**Problem**: Connection attempts timeout

**Solutions**:
1. **Increase Timeout**
   ```json
   {
     "onestream.connection.timeout": 60000
   }
   ```

2. **Check Server Status**
   - Verify OneStream is accessible
   - Check with IT for maintenance

3. **Proxy Issues**
   - Configure proxy in VS Code settings
   - May need IT assistance

## Import/Export Issues

### XML Import Fails

**Problem**: "Invalid XML" or "Failed to parse" error

**Solutions**:
1. **Verify XML Format**
   - Must be OneStream export
   - Check first line: `<?xml version="1.0"`
   - Ensure not corrupted

2. **Check Encoding**
   ```
   Should be UTF-8
   May need UTF-8 with BOM
   ```

3. **File Size Issues**
   - Very large files may timeout
   - Split into smaller exports
   - Use ZIP for multiple files

### Rules Not Organizing Correctly

**Problem**: Files in wrong folders after import

**Solutions**:
1. **Check Rule Type**
   - Verify type in XML
   - Unknown types go to "Unknown" folder

2. **Update Metadata**
   ```
   Command: OneStream: Check Metadata
   Fixes organization issues
   ```

3. **Manual Move**
   - Move file to correct folder
   - Run "Update Moved Files"

### Export Creates Invalid XML

**Problem**: Generated XML won't import to OneStream

**Solutions**:
1. **Check Metadata**
   ```
   Right-click file → Edit Metadata
   Ensure all required fields present
   ```

2. **Verify Structure**
   - Preview XML before generating
   - Compare with working export

3. **Encoding Issues**
   ```json
   {
     "onestream.xml.encoding": "utf-8-bom"
   }
   ```

## SQL Editor Problems

### Query Timeout

**Problem**: "Query execution timeout" error

**Solutions**:
1. **Optimize Query**
   ```sql
   -- Add TOP clause
   SELECT TOP 1000 * FROM Table
   
   -- Add time filters
   WHERE Date > DATEADD(day, -30, GETDATE())
   
   -- Use NOLOCK
   FROM Table WITH (NOLOCK)
   ```

2. **Increase Timeout**
   ```json
   {
     "onestream.sql.queryTimeout": 300
   }
   ```

3. **Break into Smaller Queries**
   - Split complex queries
   - Run in batches

### No IntelliSense

**Problem**: Auto-complete not working

**Solutions**:
1. **Wait for Schema Load**
   - Takes 10-30 seconds on first open
   - Check status bar for "Loading schema..."

2. **Refresh Schema**
   ```
   SQL Editor → Refresh Schema button
   ```

3. **Check Connection**
   - Verify connected to database
   - May need new token

### Results Not Displaying

**Problem**: Query runs but no results shown

**Solutions**:
1. **Check Query**
   - Ensure SELECT statement
   - Verify returns data

2. **Result Limit**
   ```json
   {
     "onestream.sql.resultLimit": 10000
   }
   ```

3. **Memory Issues**
   - Large results may fail
   - Use TOP to limit rows

## Performance Issues

### Extension Running Slowly

**Problem**: Operations take long time

**Solutions**:
1. **Reduce File Count**
   - Work with subsets
   - Archive old files

2. **Clear Cache**
   ```
   Command: OneStream: Clear Cache
   ```

3. **Increase Memory**
   ```json
   {
     "files.watcherExclude": {
       "**/GeneratedXML/**": true,
       "**/.onestream-cache/**": true
     }
   }
   ```

### Import Very Slow

**Problem**: Large XML takes forever

**Solutions**:
1. **Check File Size**
   - Files >100MB will be slow
   - Consider splitting

2. **Disable Other Extensions**
   - Temporarily disable others
   - May have conflicts

3. **Use ZIP Instead**
   - ZIP processing often faster
   - Better for multiple files

### VS Code Freezing

**Problem**: IDE becomes unresponsive

**Solutions**:
1. **Exclude Folders**
   ```json
   {
     "files.exclude": {
       "**/GeneratedXML": true,
       "**/*.generated.xml": true
     }
   }
   ```

2. **Limit Operations**
   - Select fewer files
   - Process in batches

3. **Restart VS Code**
   - Save work first
   - Developer: Reload Window

## Extension Errors

### "License Invalid" (Premium)

**Problem**: License not recognized

**Solutions**:
1. **Check Key Format**
   ```
   Correct: XXXXXX-XXXXXX-XXXXXX-XXXXXX
   6 chars - 6 chars - 6 chars - 6 chars
   ```

2. **Verify Email**
   - Must match purchase email
   - Case-sensitive

3. **Reactivate**
   ```
   Command: OneStream: Deactivate License
   Command: OneStream: Activate License
   ```

### "Metadata Corrupted"

**Problem**: Metadata file errors

**Solutions**:
1. **Regenerate Metadata**
   ```
   Delete: .onestream-metadata/metadata.json
   Command: OneStream: Check Metadata
   ```

2. **Restore from Backup**
   - Check Git history
   - Restore previous version

3. **Manual Fix**
   - Open metadata.json
   - Fix JSON syntax errors

### "Permission Denied"

**Problem**: Can't write files

**Solutions**:
1. **Check Folder Permissions**
   - Ensure write access
   - May need admin rights

2. **Antivirus Interference**
   - Add folder to exceptions
   - Temporarily disable to test

3. **File Locks**
   - Close files in other programs
   - Restart VS Code

## Debug Mode

### Enable Debug Logging

**Settings.json**:
```json
{
  "onestream.debug": true,
  "onestream.logLevel": "verbose",
  "onestream.sql.debug": true,
  "onestream.sql.logQueries": true
}
```

### View Debug Output

1. **Open Output Panel**
   ```
   View → Output
   or Ctrl+Shift+U
   ```

2. **Select Channel**
   - Dropdown: "OneStream Code Utility"
   - Shows detailed logs

3. **Save Logs**
   - Right-click in Output
   - "Save Output As..."

### Common Debug Messages

| Message | Meaning | Action |
|---------|---------|--------|
| "Extension activated" | Started successfully | None needed |
| "Connection failed: 401" | Auth error | Update token |
| "Timeout waiting for response" | Network issue | Check connection |
| "Invalid XML structure" | Parse error | Check file format |
| "Rate limit exceeded" | Too many requests | Wait and retry |

### Report Issues

When reporting bugs, include:
1. **Extension Version**
   ```
   Extensions → OneStream Code Utility → Version
   ```

2. **VS Code Version**
   ```
   Help → About → Copy
   ```

3. **Error Messages**
   - From Output panel
   - Include stack traces

4. **Steps to Reproduce**
   - Exact sequence
   - Sample files if possible

5. **Debug Logs**
   - Enable debug mode
   - Capture relevant logs

---

**Still need help?** Check [FAQ](FAQ) or post in [GitHub Issues](https://github.com/Joren73/onestream-xml-generator-issues/issues)