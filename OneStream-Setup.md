# OneStream Setup Guide

This guide covers the OneStream-side setup required to use the OneStream Code Utility extension, including REST API configuration and package import.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Importing the OneStream Package](#importing-the-onestream-package)
- [Setting Up REST API Connection](#setting-up-rest-api-connection)
- [Obtaining a Bearer Token](#obtaining-a-bearer-token)
- [Token Management](#token-management)
- [Troubleshooting](#troubleshooting)

## Prerequisites

Before you begin, ensure you have:
- OneStream Version 7.0 or higher
- Administrative or appropriate permissions in OneStream
- Access to OneStream's Application Import functionality
- Network access between VS Code and OneStream server

**For SQL Features (Premium)**: You'll also need to import the [OCE Assembly](OCE-Assembly-Setup) into OneStream.

## Importing the OneStream Package

The OneStream package provides essential components for enabling REST API access and supporting the extension's functionality.

### Package Contents
- REST API endpoint configurations
- Authentication components for bearer token validation
- Business rule templates for data access
- Database query permissions setup
- Error logging framework integration

### Import Process

1. **Download the Package**
   - Contact OneStream Code Utility support for the package file
   - File format: `.zip` or `.xml` OneStream package
   - Package name: `OneStreamCodeUtility_API.zip`

2. **Access OneStream Application**
   - Log into OneStream with administrator privileges
   - Navigate to Application tab
   - Select "Application Import/Export" from the Tools menu

3. **Import the Package**
   - Click "Import" button in the Application Import/Export window
   - Browse and select the OneStream Code Utility package file
   - Import Options:
     - ✅ Import Business Rules
     - ✅ Import Dashboard Components
     - ✅ Import Application Server Settings
     - ❌ Clear Target Before Import (leave unchecked)
   - Click "Import" to begin the process
   - Wait for "Import Successful" confirmation

4. **Verify Installation**
   - Navigate to Business Rules to verify new rules were added
   - Check System Configuration for REST API settings
   - Confirm API endpoints are visible in the Application Server configuration
   - Test a simple API call to verify connectivity

### Post-Import Configuration
- Grant appropriate user permissions for REST API access
- Configure API timeout settings if needed (default: 120 seconds)
- Enable API logging for troubleshooting (optional)
- Set up user groups with appropriate data access permissions

## Setting Up REST API Connection

The OneStream Code Utility uses OneStream's REST API to communicate with the platform.

### Enabling REST API Access

The OneStream REST API must be enabled and configured after package import.

1. **System Configuration**
   - Navigate to System → System Configuration → Application Server
   - Enable "REST API" checkbox under Web Services
   - Configure API Settings:
     - API Base URL: Your OneStream server URL
     - Authentication Method: Bearer Token
     - Session Timeout: 28800 seconds (8 hours recommended)
   - Security Settings:
     - Enable HTTPS Only: Yes (required)
     - Allow Cross-Origin Requests: No (unless specifically needed)
     - IP Whitelist: Configure if required by your organization

2. **User Permissions**
   - Navigate to Security → Users or Groups
   - Required permissions for API access:
     - "Access Application" - Basic access permission
     - "Run Business Rules" - Execute queries and retrieve data
     - "View Error Log" - For error log viewer feature
     - "Design Business Rules" - For rule synchronization
   - Grant permissions through:
     - Direct user assignment, or
     - Group membership (recommended)
   - Verify permissions in Security → User Maintenance

3. **Application Settings**
   - Navigate to Application → Application Properties
   - Enable API endpoints:
     - `/api/BusinessRule/Execute` - For running queries
     - `/api/DataManagement/ExportData` - For data export
     - `/api/Security/Authenticate` - For token validation
   - Configure rate limiting if needed (default: unlimited)
   - Set maximum query execution time (30-600 seconds)

## Obtaining a Bearer Token

Bearer tokens are required for authentication between the extension and OneStream.

### Method 1: Browser Developer Tools (Most Common)

1. **Login to OneStream**
   - Open Chrome, Edge, or Firefox browser
   - Navigate to your OneStream URL (e.g., `https://onestream.company.com`)
   - Log in with your credentials

2. **Open Developer Tools**
   - Press F12 (or right-click → Inspect)
   - Navigate to the Network tab
   - Optional: Filter by "XHR" or "Fetch" to reduce noise
   - Clear the network log for a fresh start

3. **Capture the Token**
   - In OneStream, perform any action (e.g., open a cube view, run a report)
   - Look for API calls to endpoints like:
     - `/api/Dashboard/GetDashboard`
     - `/api/DataManagement/GetData`
     - `/api/BusinessRule/Execute`
   - Click on any API request
   - Go to the "Headers" tab
   - Find the "Request Headers" section
   - Look for `Authorization: Bearer eyJ0eXAiOi...` (long string)

4. **Copy the Token**
   - Copy the entire value after "Bearer " (including all characters)
   - Token format: `eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...` (can be 500+ characters)
   - Do NOT include the word "Bearer" when pasting into VS Code
   - Save securely - treat this like a password

### Method 2: OneStream REST API Explorer (If Available)

Some OneStream installations include a REST API Explorer:

1. **Access API Explorer**
   - Navigate to your OneStream URL
   - Append `/api/explorer` to the URL
   - Log in if prompted

2. **Generate Token**
   - Click "Authorize" button
   - Enter credentials
   - Token will be displayed and used for API testing
   - Copy token for use in VS Code

**Note**: This feature may not be available in all OneStream installations.

### Method 3: PowerShell Script

Generate a token programmatically using PowerShell:

```powershell
# OneStream API Authentication
$baseUrl = "https://your-onestream-server.com"
$username = "your-username"
$password = "your-password"

# Create authentication request
$authBody = @{
    userName = $username
    password = $password
} | ConvertTo-Json

# Request token
$response = Invoke-RestMethod -Uri "$baseUrl/api/Authentication/Authenticate" `
    -Method POST `
    -Body $authBody `
    -ContentType "application/json"

# Display token
Write-Host "Bearer Token: $($response.token)"
```

**Security Note**: Never hardcode credentials in scripts. Use secure credential storage.

## Token Management

### Token Duration

#### Default Lifespan
- **Standard duration**: 8 hours (28,800 seconds)
- **Idle timeout**: 30 minutes of inactivity
- **Maximum duration**: 24 hours (configurable by admin)

#### Configuration
Token duration is configured in OneStream by administrators:
- System → System Configuration → Security Settings
- "Session Timeout" setting (in seconds)
- "Remember Me Duration" for extended sessions

#### Checking Token Expiry
1. **In VS Code Extension**:
   - Connection panel shows expiry date if tracked
   - Status bar indicates when token is expired
   - Connection test will fail if expired

2. **Manual Check**:
   - Tokens are JWT format - can decode at jwt.io (remove sensitive data)
   - Look for "exp" claim in payload
   - Value is Unix timestamp of expiration

### Token Renewal

When your token expires:

1. **Identify Expiration**
   - Extension will show connection errors
   - "Unauthorized" or "401" errors appear
   - Connection test fails

2. **Obtain New Token**
   - Follow the same process as initial token acquisition
   - OneStream does not support token refresh - must get new token
   - No automatic renewal available - manual process required
   - Best practice: Set calendar reminder before expiry

3. **Update in Extension**
   - Open Connections panel in VS Code
   - Edit connection
   - Paste new bearer token
   - Test connection

### Security Best Practices

- **Never share bearer tokens**
- **Store tokens securely** (extension encrypts them locally)
- **Rotate tokens regularly**
- **Use separate tokens for different environments**
- **Limit token scope**: Request minimum necessary permissions
- **Monitor token usage**: Check OneStream audit logs regularly
- **Revoke compromised tokens**: Contact OneStream admin immediately
- **Use separate tokens**: Different tokens for dev/test/prod

## Troubleshooting

### Common Issues

#### Cannot Find Bearer Token
**Problem**: No Authorization header in network requests

**Possible Solutions**:
- Ensure you're looking at API calls, not page loads
- Try performing data operations (open cube view, run calculation)
- Check for token in cookies or session storage as alternative
- Some OneStream versions use different header names (X-Auth-Token)
- Clear browser cache and re-login
- Try different browser (Chrome/Edge recommended)

#### Token Appears Invalid
**Problem**: Token copied but connection fails

**Possible Solutions**:
- Ensure you copied the complete token (can be 500+ characters)
- Remove "Bearer " prefix if accidentally included
- Check for extra spaces, line breaks, or quotes
- Verify token hasn't expired (typically 8 hours)
- Token should start with "eyJ" (base64 encoded JWT)
- Try getting a fresh token

#### Connection Test Fails
**Problem**: Valid token but cannot connect

**Possible Solutions**:
- Verify OneStream URL format (https://server)
- Check application name spelling
- Confirm REST API is enabled
- Verify network connectivity
- Check firewall rules for HTTPS (port 443) access
- Configure proxy settings in VS Code if behind corporate proxy
- Verify VPN connection if required for OneStream access

#### Permission Denied
**Problem**: Connected but operations fail

**Possible Solutions**:
- Check user permissions in OneStream
- Verify application access rights
- Required roles: "Application User" at minimum
- Additional roles for premium features:
  - "Business Rule Designer" for sync
  - "Administrator" for full access
- Verify in OneStream: Security → User Maintenance → View Permissions

### OneStream Configuration Checklist

Before using the extension, verify:

- [ ] OneStream package imported successfully
- [ ] REST API enabled in OneStream
- [ ] User has appropriate permissions
- [ ] Bearer token obtained and valid
- [ ] Network connectivity established
- [ ] Application name correct
- [ ] Firewall allows HTTPS traffic to OneStream
- [ ] VS Code has internet access
- [ ] Time sync between client and server (for token validation)

## Additional Resources

### OneStream Documentation
- [OneStream Community](https://community.onestream.com) - Official forums and docs
- [OneStream Academy](https://academy.onestream.com) - Training materials
- OneStream REST API documentation (available in your OneStream instance at `/api/docs`)

### Support
- For extension issues: [GitHub Issues](https://github.com/Joren73/onestream-xml-generator-issues/issues)
- For OneStream platform issues: Contact your OneStream administrator or OneStream support

---

## Next Steps

After completing the OneStream setup:

1. **Configure VS Code Extension**
   - Install OneStream Code Utility from VS Code marketplace
   - Add your first connection using the bearer token
   - Test connection to verify setup
   - See [Installation & Setup](Installation-Setup) for details

2. **For Premium Features**
   - Import the [OCE Assembly](OCE-Assembly-Setup) for SQL capabilities
   - Activate your license or start free trial
   - Configure additional security if needed
   - See [Premium Features](Premium-Features) for capabilities

3. **Start Development**
   - Import existing OneStream files
   - Set up folder structure
   - Begin working with business rules
   - See [Quick Start Guide](Installation-Setup#quick-start)

4. **Explore Features**
   - Try free features first
   - Consider premium trial for advanced capabilities
   - See [Free Features](Free-Features) and [Premium Features](Premium-Features)

---

**Need Help?**
- [Troubleshooting Guide](Troubleshooting) - Common setup issues
- [FAQ](FAQ) - Frequently asked questions
- [GitHub Issues](https://github.com/Joren73/onestream-xml-generator-issues/issues) - Report problems or request features