# OCE Assembly Setup Guide

## Required Component for VS Code Extension SQL Features

**IMPORTANT**: The OneStream Code Extension (OCE) assembly must be imported into your OneStream application for the VS Code extension's SQL-related features to work. This assembly provides three Dashboard DataSet adapters that the extension uses.

## Table of Contents
- [Overview](#overview)
- [What is the OCE Assembly?](#what-is-the-oce-assembly)
- [Installation Process](#installation-process)
- [How It Works](#how-it-works)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Verification](#verification)
- [Maintenance](#maintenance)

## Overview

The OCE assembly is a simple OneStream Dashboard DataSet business rule that provides three data adapters for the VS Code extension. Without this component installed in your OneStream application, the following features will NOT work:

- ❌ SQL Query Editor
- ❌ Database Schema IntelliSense
- ❌ Connection listing

Only the basic import/export features work without the OCE assembly.

## What is the OCE Assembly?

### Component Details

**Name**: `SQL_Data.vb`  
**Type**: Dashboard DataSet Business Rule  
**Namespace**: `Workspace.__WsNamespacePrefix.__WsAssemblyName.BusinessRule.DashboardDataSet.SQL_Data`  
**Purpose**: Provides three data adapters for SQL operations

### What It Actually Does

The OCE assembly provides exactly THREE data adapters:

1. **RunSQL** - Executes SQL queries sent from VS Code
2. **GetSchema** - Returns database schema information for IntelliSense
3. **ListConnections** - Lists available database connections

That's it. The OCE assembly is just a simple pass-through that:
- **Receives SQL queries** from the VS Code extension via OneStream's REST API
- **Executes them** using OneStream's built-in SQL capabilities
- **Returns results** back to VS Code

## Installation Process

### Step 1: Obtain the OCE Assembly ZIP File

The OCE assembly ZIP file is provided when you purchase or activate a license for the VS Code extension. This is a pre-packaged OneStream import file containing the encrypted business rule.

### Step 2: Import into OneStream

1. **Log into OneStream** with administrator privileges
2. **Navigate to**: Application → Load/Extract
3. **Click**: Load
4. **Select**: The provided OCE assembly ZIP file
5. **Import Type**: Select "Application Zip File"
6. **Click**: Load

The assembly will be imported as an encrypted Dashboard DataSet business rule. You will not be able to view or edit the source code as it is encrypted for intellectual property protection.

### Step 3: Verify Installation

1. **Navigate to**: Application → Business Rules → Dashboard DataSet
2. **Look for**: `SQL_Data` rule
3. **Status Check**: Should show as "Compiled" (you won't be able to view the code as it's encrypted)

### Step 4: Configure Security (if needed)

Depending on your OneStream configuration, you may need to:
1. **Grant users access** to execute Dashboard DataSets
2. **Ensure users have** appropriate database query permissions

### Step 5: Test the Installation

Test from VS Code:
1. Configure a connection with a valid bearer token
2. Open SQL Query Editor (Cmd/Ctrl+Shift+Q)
3. Run: `SELECT 1 AS Test`
4. Should return result without errors

## How It Works

### Simple Architecture

```
VS Code Extension
       ↓
[REST API Call to OneStream]
       ↓
OneStream handles authentication
       ↓
OCE Assembly (Dashboard DataSet)
       ↓
Runs one of 3 adapters
       ↓
Returns results
```

### The Three Adapters

1. **RunSQL Adapter**:
   - Receives SQL query string
   - Executes it using OneStream's SQL capabilities
   - Returns results as DataTable

2. **GetSchema Adapter**:
   - Queries database metadata
   - Returns table and column information
   - Used for IntelliSense in VS Code

3. **ListConnections Adapter**:
   - Returns available database connections
   - Based on user's OneStream permissions

### Important Points

- **OneStream handles ALL authentication** - The OCE assembly doesn't do any authentication
- **OneStream handles ALL security** - User permissions are enforced by OneStream
- **The OCE is just a pass-through** - It doesn't validate, authenticate, or modify anything
- **Bearer tokens are validated by OneStream** - Not by the OCE assembly

## Security

### How Security Works

**All security is handled by OneStream:**

1. **Authentication**: OneStream validates the bearer token before the OCE assembly even sees the request
2. **Authorization**: OneStream checks if the user can execute Dashboard DataSets
3. **Data Access**: OneStream enforces database permissions based on the user's security settings
4. **No Bypass**: The OCE assembly cannot bypass any OneStream security

### What the OCE Assembly DOESN'T Do

- ❌ Doesn't authenticate users
- ❌ Doesn't validate tokens
- ❌ Doesn't check permissions
- ❌ Doesn't provide any security features
- ❌ Doesn't store any credentials

The OCE assembly is simply a Dashboard DataSet that runs SQL queries when OneStream tells it to.

## Troubleshooting

### Common Issues

#### 1. "Failed to execute SQL" Error
**Cause**: OCE assembly not installed or not accessible

**Solution**:
- Verify OCE assembly is imported
- Check user has access to Dashboard DataSet rules
- Confirm assembly is compiled without errors

#### 2. "Connection refused" Error
**Cause**: REST API not enabled or bearer token invalid

**Solution**:
- Verify REST API is enabled in OneStream
- Generate new bearer token
- Check token hasn't expired

#### 3. "No database connections found"
**Cause**: User lacks permissions or connections not configured

**Solution**:
- Verify user has database connection permissions
- Check external database connections are configured
- Ensure Framework database access is granted

#### 4. IntelliSense Not Working
**Cause**: GetDatabaseSchema endpoint failing

**Solution**:
- Check OCE assembly version matches extension version
- Verify user has schema read permissions
- Test with simple query first

### Debug Steps

1. **Check OneStream Error Logs**:
   - Look for entries with `[SQL_Data]` prefix
   - Review error messages and stack traces

2. **Test Direct Execution**:
   - In OneStream, create test dashboard
   - Add Dashboard DataSet component
   - Select `SQL_Data` → `VSCodeSQL`
   - Test with simple query

3. **Verify Permissions**:
   - User must be in maintenance group
   - Database permissions must be granted
   - REST API access must be enabled

## Verification

### Confirming Installation

#### From OneStream:
1. Navigate to Business Rules
2. Find `SQL_Data` under Dashboard DataSet
3. Status should show "Compiled"
4. No error indicators

#### From VS Code:
1. Configure connection with bearer token
2. Open SQL Query Editor (Cmd/Ctrl+Shift+Q)
3. Run test query:
   ```sql
   SELECT 
       DB_NAME() AS DatabaseName,
       @@VERSION AS ServerVersion,
       SYSTEM_USER AS CurrentUser
   ```
4. Should return results without errors

### Testing Each Feature

#### SQL Query Editor
```sql
-- Test SELECT
SELECT TOP 10 * FROM Users

-- Test with WHERE
SELECT * FROM ErrorLog 
WHERE ErrorTime > DATEADD(hour, -24, GETDATE())
```

#### Error Log Viewer
- Click Error Log icon in status bar
- Enter username (optional)
- Click Search
- Should display error records

#### Database Connections
- Open SQL Editor
- Connection dropdown should list:
  - Application Database
  - Framework Database (if permitted)
  - External databases (if configured)

#### IntelliSense
- Type `SELECT * FROM ` in SQL editor
- Should show table name suggestions
- After selecting table, typing `.` should show columns

## Maintenance

### Updates
When updating the VS Code extension:
1. Check if OCE assembly has updates
2. Re-import if new version available
3. Test all features after update

### Version Compatibility
- Extension version should match OCE assembly version
- Backward compatibility maintained for minor versions
- Major version updates may require re-import

### Monitoring
- Review OneStream error logs weekly
- Monitor SQL execution frequency
- Check for failed authentication attempts
- Track query performance

## Summary

The OCE assembly is a simple Dashboard DataSet that provides three data adapters for SQL operations. Without it:

✅ **Basic features work**: Import/Export XML, file organization  
❌ **SQL features fail**: SQL Editor, Schema IntelliSense, Connection listing

**Key Points**:
1. Must be imported into EACH OneStream application you want to query
2. It's just 3 simple data adapters - nothing complex
3. OneStream handles ALL authentication and security
4. The OCE doesn't store, validate, or authenticate anything
5. It simply runs SQL queries when asked by OneStream

## Support

If you encounter issues with the OCE assembly:

1. **Check OneStream Permissions**: Ensure user can execute Dashboard DataSets
2. **Verify Installation**: Check that SQL_Data appears in Dashboard DataSets
3. **Test in OneStream**: Try running the adapters directly in a dashboard
4. **GitHub Issues**: [Report bugs or request features](https://github.com/Joren73/onestream-xml-generator-issues/issues)

---

**Related Documentation**:
- [OneStream Setup](OneStream-Setup) - Initial OneStream configuration
- [SQL Query Editor](SQL-Query-Editor) - Using the SQL features
- [Premium Features](Premium-Features) - Overview of premium capabilities
- [Troubleshooting](Troubleshooting) - General troubleshooting guide

*The OCE assembly is a simple, required component for SQL features. OneStream handles all security - the OCE just runs queries.*