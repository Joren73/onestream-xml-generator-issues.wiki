# Frequently Asked Questions

## General Questions

### What is OneStream Code Utility?
OneStream Code Utility is a VS Code/Cursor extension that enables developers to manage OneStream business rules locally, with features for importing/exporting XML, organizing files, version control, and (in premium) direct database access.

### Is this extension official OneStream software?
No, this is an independent tool developed to enhance the OneStream development experience. It's not affiliated with or endorsed by OneStream Software.

### What versions of OneStream are supported?
The extension supports OneStream Version 7.0 and higher. Some features may work with earlier versions but are not officially supported.

### Can I use this with Cursor IDE?
Yes! The extension works with both VS Code and Cursor IDE. Installation and features are identical in both environments.

## Installation Questions

### Where can I install the extension?
The extension is available exclusively through the VS Code Marketplace. Search for "OneStream Code Utility" in the Extensions panel.

### Do I need to install anything else?
No additional software is required for basic features. Premium features require a valid OneStream connection with appropriate permissions.

### Can I use this offline?
Yes, all free features work offline. Premium features require an internet connection to communicate with OneStream.

### How do I update the extension?
VS Code/Cursor automatically notifies you of updates. You can also manually check: Extensions → OneStream Code Utility → Check for Updates.

## Free Features Questions

### What's included in the free version?
- Import/Export XML and ZIP files
- File organization by rule type
- Metadata management
- Assembly support
- Project setup tools
- All local file operations

### Are there any limitations on free features?
No, all free features are fully functional with no restrictions on file size, number of rules, or usage.

### Can I use free features commercially?
Yes, free features can be used for commercial projects without any licensing requirements.

### Will free features always remain free?
Yes, current free features will always remain free. New features may be added as free or premium.

## Premium Features Questions

### What's included in premium?
- SQL Query Editor
- Error Log Viewer
- Rule Synchronization
- Connection Management
- AI Assistant Integration
- Priority support

### How does the free trial work?
- 14-day full access to all premium features
- Credit card required (managed via Stripe)
- No charges during trial period
- Cancel anytime during trial
- Automatically converts to paid subscription after trial
- Can downgrade to free version before trial ends

### Can I share a premium license?
No, licenses are per-user and non-transferable. Team licenses are available for organizations.

### What happens when my license expires?
Premium features become unavailable, but all free features continue working. Your configurations and connections are preserved.

## Import/Export Questions

### What file types can I import?
- ExtensibilityRules.xml
- FinanceRules.xml
- DataSources.xml
- ApplicationWorkspaces.xml
- TransformationRules.xml
- Any OneStream XML export
- ZIP files containing XML

### Why are some rules marked as encrypted?
OneStream allows rule encryption for intellectual property protection. Encrypted rules cannot be viewed or edited and are skipped during import.

### Can I import multiple files at once?
Yes, use a ZIP file to import multiple XML files simultaneously. The extension will process all files automatically.

### How do I handle large XML files?
The extension handles files of any size. For very large files (>100MB), import may take longer but will complete successfully.

## File Organization Questions

### Can I customize the folder structure?
Yes, add custom folders in settings:
```json
{
  "onestream.customFolders": ["MyCustomFolder", "Testing"]
}
```

### What happens to unsupported rule types?
Unknown rule types are placed in an "Unknown" folder and can still be exported back to XML.

### Can I reorganize files after import?
Yes, files can be moved freely. Run "Update Moved Files" to update metadata with new paths.

### How are assemblies organized?
Assemblies maintain OneStream's hierarchy:
```
/Assemblies/[Workspace]/[MaintenanceUnit]/[Assembly]/files
```

## SQL Editor Questions (Premium)

### What databases can I query?
- Framework database (system tables)
- Application database (business data)
- Stage database (if configured)
- External databases (with setup)

### Why doesn't PRINT work in queries?
OneStream's API doesn't support PRINT statements. Use SELECT to return data instead.

### What's the query timeout?
Default is 120 seconds, configurable up to 600 seconds in settings.

### Can I modify data?
By default, queries are read-only. Write access depends on your OneStream permissions and configuration.

## Error Log Questions (Premium)

### How often do error logs refresh?
Manual refresh by default. Auto-refresh can be enabled with configurable intervals (minimum 30 seconds).

### How far back can I view errors?
This depends on your OneStream configuration. Typically 30-90 days of history is available.

### Can I filter errors by user?
Yes, enter a username in the filter field to see only that user's errors.

### What do error levels mean?
- Level 0: Information
- Level 1: Warning
- Level 2: Error
- Level 3: Critical

## Synchronization Questions (Premium)

### What does "Pull All Rules" download?
All unencrypted business rules you have permission to access in the current application.

### How do I know if files are out of sync?
Run "Check Sync Status" to compare local files with database versions.

### Can I push changes back to OneStream?
Not directly through the extension. Generate XML and import through OneStream's interface.

### What happens to encrypted rules?
Encrypted rules are skipped during synchronization to protect intellectual property.

## Connection Questions (Premium)

### How do I get a bearer token?
1. Login to OneStream in browser
2. Open Developer Tools (F12)
3. Go to Network tab
4. Find request with Authorization header
5. Copy token value

### How long do tokens last?
Token lifespan depends on OneStream configuration, typically 8-24 hours. The extension alerts you when tokens expire.

### Is my connection secure?
Yes, all connections use HTTPS and tokens are encrypted locally. No data is sent to third parties.

### Can I connect to multiple environments?
Yes, add multiple connections and switch between them using the status bar selector.

## Troubleshooting Questions

### Why can't I see the OneStream icon?
Right-click the Activity Bar and ensure "OneStream" is checked. Restart VS Code if needed.

### Commands aren't working
1. Check extension is enabled
2. Verify license (for premium commands)
3. Check Output panel for errors
4. Restart VS Code

### Import fails with "Invalid XML"
Ensure the file is a valid OneStream export. Check encoding (should be UTF-8) and that file isn't corrupted.

### "Connection failed" error
- Verify network connectivity
- Check bearer token is valid
- Confirm server URL is correct
- Ensure firewall allows HTTPS

## Version Control Questions

### Should I commit generated XML files?
No, add `GeneratedXML/` to .gitignore. Only commit source files.

### What files should be in .gitignore?
```gitignore
.onestream-metadata/connections.json
GeneratedXML/
*.tmp
*.bak
```

### Can multiple developers work on the same project?
Yes, use Git for version control. Each developer needs their own OneStream connection.

### How do I handle merge conflicts?
Business rules are text files, so standard Git merge strategies work. Review carefully for logic conflicts.

## Performance Questions

### The extension is slow with many files
- Limit operations to specific folders
- Clear old generated files
- Increase VS Code memory if needed

### Import takes a long time
Large XML files take time to parse. Progress is shown in the status bar. Import completes even if it seems frozen.

### SQL queries timeout
- Optimize queries with appropriate WHERE clauses
- Use TOP to limit results
- Increase timeout in settings if needed

## Support Questions

### How do I report a bug?
Create an issue on the [GitHub Issues page](https://github.com/Joren73/onestream-xml-generator-issues/issues) with:
- Extension version
- VS Code version
- Error messages
- Steps to reproduce

### Is there documentation?
Yes, comprehensive documentation is available in this wiki.

### Can I request features?
Yes, submit feature requests through [GitHub Issues](https://github.com/Joren73/onestream-xml-generator-issues/issues).

### Is there community support?
Yes, get help through [GitHub Issues](https://github.com/Joren73/onestream-xml-generator-issues/issues) for questions and support.

---

**Still have questions?** Check [Troubleshooting](Troubleshooting) or [Report an Issue](https://github.com/Joren73/onestream-xml-generator-issues/issues)