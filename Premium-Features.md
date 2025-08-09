# Premium Features

Unlock advanced capabilities with OneStream Code Utility Premium. These features provide direct database access, real-time synchronization, and powerful development tools.

## Table of Contents
- [License Activation](#license-activation)
- [Connection Management](#connection-management)
- [SQL Query Editor](#sql-query-editor)
- [Error Log Viewer](#error-log-viewer)
- [Rule Synchronization](#rule-synchronization)
- [AI Assistant Integration](#ai-assistant-integration)

## License Activation

### Free Trial
Start with a 14-day free trial to explore all premium features.

```
Command: OneStream: Start Free Trial
Enter email → Stripe checkout → Trial begins
```

#### Trial Features
- Full premium access for 14 days
- Credit card required for trial (via Stripe)
- No charges during 14-day trial period
- Cancel anytime without charges
- Automatic conversion to paid subscription after trial
- Managed securely through Stripe payment processing

### Purchase License

#### License Type
| Type | Duration | Price | Details |
|------|----------|-------|---------|
| Per User | Monthly | $4.95/month | Billed monthly via Stripe |

- Simple per-user licensing
- Monthly subscription
- Cancel anytime
- Secure payment via Stripe
- Automatic renewal

#### Activation Steps
1. Purchase at [OneStream Code Utility Pricing](https://vscode-license.onpointepm.co/pricing)
2. Receive license key via email
3. Run: "OneStream: Activate License"
4. Enter key: `XXXXXX-XXXXXX-XXXXXX-XXXXXX`
5. Verify activation in status bar

### License Management

#### Check Status
```
Command: OneStream: View License Status
Shows: Type, Expiration, Features
```

#### Transfer License
```
Command: OneStream: Deactivate License
Allows: Move to different machine
```

## Connection Management

### Adding Connections

Create and manage secure connections to OneStream environments through the Connections panel.

#### Connection Process
1. Click connection status bar item or open Connections panel
2. Click "Add Connection" button
3. Enter required connection information
4. Test connection to verify
5. Set as active connection if desired

#### Required Information

| Field | Description | Required |
|-------|-------------|----------|
| **Name** | Display name for connection | Yes |
| **Base URL** | OneStream server (https://server) | Yes |
| **Application Name** | OneStream application | Yes |
| **Bearer Token** | Authentication token | Yes |
| **Environment** | dev/test/prod (for indicators) | Optional |
| **Token Expiry** | Token expiration date | Optional |
| **Framework Connection** | Use Framework database | Optional |

### Obtaining Bearer Token

Bearer tokens must be obtained directly from OneStream - the extension does not generate tokens.

#### Token Requirements
- **Source**: Must be obtained from OneStream
- **Format**: Standard bearer token format
- **Duration**: Depends on OneStream configuration
- **Renewal**: Manual renewal required when expired

#### Token Management
- Extension tracks expiry if provided
- Notifies when token is expired
- No automatic refresh capability
- Must manually update token

### Connection Security

#### Token Storage
- **Encryption**: Tokens encrypted locally using machine ID
- **Location**: Stored in `.onestream-metadata/connections.json`
- **Scope**: Local to machine only
- **No cloud storage**: Never transmitted to third parties

#### Security Features
- **HTTPS only**: All connections use HTTPS
- **Direct connection**: Connects directly to OneStream
- **No proxy storage**: Credentials not stored externally
- **Authorization header**: Sent as `Bearer [token]` with requests

### Multiple Environments

Manage development, testing, and production connections.

#### Multiple Connection Support
- **Unlimited connections**: Add as many as needed
- **Quick switching**: Click connection in panel to set active
- **Environment indicators**:
  - 🟢 Development (green)
  - 🟡 Test (yellow)
  - 🔴 Production (red)

#### Environment Setup
```json
{
  "connections": [
    {
      "name": "Development",
      "baseUrl": "https://dev.onestream.company.com",
      "environment": "dev",
      "indicator": "🟢"
    },
    {
      "name": "Testing",
      "baseUrl": "https://test.onestream.company.com",
      "environment": "test",
      "indicator": "🟡"
    },
    {
      "name": "Production",
      "baseUrl": "https://prod.onestream.company.com",
      "environment": "prod",
      "indicator": "🔴"
    }
  ]
}
```

#### Quick Switch
- Click environment in status bar
- Select from dropdown
- Automatic connection switch
- Visual confirmation

## SQL Query Editor

Execute SQL queries directly against OneStream databases.

### Opening the Editor
```
Command: OneStream: Open SQL Query Editor
Shortcut: Cmd+Shift+Q (Mac) / Ctrl+Shift+Q (Windows)
```

### Features

#### IntelliSense
- Table name completion
- Column suggestions
- Function hints
- Syntax validation

#### Query Execution
- Multiple statements support
- Result set tabs
- Execution time tracking
- Row count display

#### Export Options
- CSV export
- Excel export
- JSON export
- Clipboard copy

### Database Connections

#### Available Databases
| Database | Description | Access Level |
|----------|-------------|--------------|
| Framework | System tables | Read-only |
| Application | App data | Read-only |
| Stage | Staging area | Read/Write* |
| Custom | External DBs | Configured |

*Write access depends on permissions

### Query Examples

#### Business Rules
```sql
-- List all unencrypted business rules
SELECT 
    Name,
    BusinessRuleType,
    TimeModified,
    ModifiedByUserName
FROM BusinessRule
WHERE IsEncrypted = 0
ORDER BY TimeModified DESC
```

#### Error Analysis
```sql
-- Recent errors by user
SELECT 
    UserName,
    COUNT(*) as ErrorCount,
    MAX(ErrorTime) as LastError
FROM ErrorLog
WHERE ErrorTime > DATEADD(day, -7, GETDATE())
GROUP BY UserName
ORDER BY ErrorCount DESC
```

#### Performance Monitoring
```sql
-- Slow running processes
SELECT TOP 20
    ProcessName,
    StartTime,
    EndTime,
    DATEDIFF(second, StartTime, EndTime) as Duration,
    Status
FROM ProcessLog
WHERE StartTime > DATEADD(hour, -24, GETDATE())
ORDER BY Duration DESC
```

### SQL Constraints

#### OneStream Limitations
- ❌ No PRINT statements
- ❌ No GO statements  
- ❌ No USE database
- ✅ SELECT statements
- ✅ WITH (NOLOCK) supported
- ✅ Temporary tables (#temp)

#### Best Practices
1. Always use NOLOCK for production queries
2. Limit result sets (TOP clause)
3. Include time filters
4. Avoid SELECT *
5. Use indexed columns in WHERE

## Error Log Viewer

Monitor and analyze OneStream errors in real-time.

### Accessing Error Logs
```
Command: OneStream: View Error Logs
Status Bar: Click error icon (🔴)
```

### Features

#### Real-time Monitoring
- Auto-refresh (configurable interval)
- Live error count in status bar
- Desktop notifications (optional)
- Sound alerts (optional)

#### Advanced Filtering
| Filter Type | Options |
|------------|---------|
| Username | Specific user or all |
| Error Level | 0-3 (Info to Critical) |
| Time Range | Last hour/day/week/custom |
| Application | Specific app or all |
| Text Search | Error message content |

#### Detail View
- Full stack traces
- Source code location
- Memory usage at error time
- Related process information
- User context

### Error Levels

| Level | Type | Description | Action |
|-------|------|-------------|--------|
| 0 | Info | Informational messages | Monitor |
| 1 | Warning | Non-critical issues | Review |
| 2 | Error | Failures requiring attention | Investigate |
| 3 | Critical | System-level failures | Immediate action |

### Export & Analysis

#### Export Formats
- Plain text (.txt)
- CSV for Excel analysis
- JSON for programmatic processing
- Formatted HTML report

#### Analysis Tools
- Error frequency charts
- User impact analysis
- Time-based patterns
- Error categorization

## Rule Synchronization

Keep local files synchronized with OneStream database.

### Pull Operations

#### Pull All Rules
```
Command: OneStream: Pull All Unencrypted Rules
Downloads: All accessible business rules
Organizes: By type into folders
```

#### Pull Selected Rules
1. Select files in OneStream Explorer
2. Right-click → "Pull from Database"
3. Batch download with progress

#### Pull Single Rule
```
Command: OneStream: Pull Rule from Database
Search: Type rule name
Filter: By rule type
Download: Individual rule
```

### Sync Status

#### Check Status
```
Command: OneStream: Check Sync Status with Database
```

#### Status Indicators
| Status | Icon | Meaning | Action |
|--------|------|---------|--------|
| In Sync | ✅ | Local matches database | None needed |
| Out of Sync | ⚠️ | Database has newer version | Pull update |
| Local Only | ➡️ | Not in database | Push to database* |
| Remote Only | ⬅️ | Not downloaded | Pull from database |

*Requires additional setup

### Sync Reports

#### Generate Report
```
Command: OneStream: Generate Sync Report
Format: Markdown table
Location: sync-report-[timestamp].md
```

#### Report Contents
```markdown
# Sync Status Report
Generated: 2024-01-01 12:00:00

## Summary
- Total Rules: 150
- In Sync: 120
- Out of Sync: 20
- Local Only: 5
- Remote Only: 5

## Details
| Rule | Type | Status | Local Modified | Remote Modified |
|------|------|--------|----------------|-----------------|
| ... | ... | ... | ... | ... |
```

### Conflict Resolution

#### Automatic Detection
- Compares timestamps
- Identifies conflicts
- Prompts for action

#### Resolution Options
1. **Keep Local**: Preserve your changes
2. **Take Remote**: Overwrite with database
3. **Merge**: Manual merge (opens diff view)
4. **Backup Both**: Save both versions

## AI Assistant Integration

### Setup AI Assistants

Configure AI tools for OneStream development.

#### Supported AI Tools
- Claude (Anthropic)
- Cursor IDE AI
- GitHub Copilot
- ChatGPT

### Generate AI Context

```
Command: OneStream: Setup AI Assistant Documentation
```

#### Creates CLAUDE.md
```markdown
# OneStream Project Context

## Project Structure
[Automatic project analysis]

## OneStream Patterns
[Common code patterns]

## SQL Constraints
- No PRINT statements
- No GO statements
- SELECT only for queries

## Best Practices
[OneStream-specific guidance]
```

#### Creates .cursorrules
```
# Cursor IDE Rules
- Use OneStream naming conventions
- Follow VB.NET style guide
- Include error handling
- Add XML documentation
```

### AI-Assisted Development

#### Code Generation
- Business rule templates
- Error handling patterns
- Common calculations
- Data validations

#### Code Review
- Best practice checks
- Performance suggestions
- Security recommendations
- OneStream compliance

#### Documentation
- Auto-generate XML docs
- Create README files
- Document complex logic
- Generate test cases

### Custom AI Prompts

#### Business Rule Template
```
Generate a OneStream Extender rule that:
1. Validates member properties
2. Includes error handling
3. Returns calculation status
4. Follows OneStream patterns
```

#### SQL Optimization
```
Optimize this OneStream SQL query:
- Add NOLOCK hints
- Improve performance
- Follow OneStream constraints
- Add appropriate indexes
```

---

**Ready to upgrade?** [Start Free Trial](Commands-Reference#start-free-trial) or [Purchase License](https://vscode-license.onpointepm.co/pricing)

**Need help?** Visit [FAQ](FAQ) or [Report an Issue](https://github.com/Joren73/onestream-xml-generator-issues/issues)