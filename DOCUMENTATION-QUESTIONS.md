# Documentation Questions - Information Needed

This document lists all areas where accurate information is needed to complete the OneStream Code Utility wiki documentation. Please provide details for each section so the documentation can be updated with correct information.

## SQL Query Editor (Premium Feature)

### Connection and Authentication
1. **How do users actually connect to OneStream databases?**
   - [ ] What connection information is required?
   - [ ] How is authentication handled?
   - [ ] Is a bearer token used? If so, how is it obtained?
   - [ ] Are there different connection types (Framework/Application/Stage)?

2. **What databases can users query?**
   - [ ] List of available databases
   - [ ] Permissions/restrictions for each
   - [ ] Read-only or read/write access?

### Query Capabilities
3. **What are the actual SQL limitations?**
   - [ ] Can users use PRINT statements?
   - [ ] Can users use GO statements?
   - [ ] What SQL operations are supported/restricted?
   - [ ] Maximum query timeout?
   - [ ] Result set size limits?

4. **Editor Features**
   - [ ] Is there IntelliSense/auto-completion?
   - [ ] Syntax highlighting available?
   - [ ] Can users save queries?
   - [ ] Query history functionality?
   - [ ] Export capabilities (CSV, Excel, JSON)?

5. **Interface Details**
   - [ ] How is the SQL editor accessed?
   - [ ] What does the interface look like?
   - [ ] Keyboard shortcuts available?
   - [ ] Multiple result set support?

## Error Log Viewer (Premium Feature)

6. **How does error log viewing actually work?**
   - [ ] Where do the error logs come from?
   - [ ] Real-time or historical viewing?
   - [ ] How far back can users view logs?

7. **Filtering and Search**
   - [ ] What filtering options are available?
   - [ ] Can users filter by username?
   - [ ] Error level filtering?
   - [ ] Date range selection?
   - [ ] Text search capabilities?

8. **Error Details**
   - [ ] What information is displayed for each error?
   - [ ] Stack trace availability?
   - [ ] Error levels/severities?

9. **Export and Actions**
   - [ ] Can users export error logs?
   - [ ] What formats are supported?
   - [ ] Auto-refresh functionality?
   - [ ] Notification settings?

## Rule Synchronization (Premium Feature)

10. **How does rule synchronization work?**
    - [ ] Is it one-way (pull only) or bi-directional?
    - [ ] What triggers a sync?
    - [ ] How are conflicts handled?

11. **Pull Operations**
    - [ ] What exactly gets pulled from OneStream?
    - [ ] Are encrypted rules handled? How?
    - [ ] Batch processing available?
    - [ ] Progress tracking?

12. **Sync Status**
    - [ ] How is sync status determined?
    - [ ] What statuses are possible?
    - [ ] Visual indicators in the UI?
    - [ ] Sync reports available?

13. **Limitations**
    - [ ] What can't be synced?
    - [ ] Performance considerations?
    - [ ] Network requirements?

## Connection Management (Premium Feature)

14. **How are connections actually configured?**
    - [ ] Step-by-step process?
    - [ ] Required fields?
    - [ ] Optional settings?

15. **Bearer Token Process**
    - [ ] Exact steps to obtain a bearer token?
    - [ ] How long do tokens last?
    - [ ] Automatic refresh available?
    - [ ] Token storage/security?

16. **Multiple Connections**
    - [ ] Can users have multiple connections?
    - [ ] How to switch between them?
    - [ ] Environment indicators?

## AI Assistant Integration (Premium Feature)

17. **What AI configuration is actually created?**
    - [ ] Which files are generated?
    - [ ] What AI tools are supported?
    - [ ] Customization options?
    - [ ] How does it help with OneStream development?

## Configuration Settings

18. **What settings are actually available?**
    - [ ] List of all configurable settings
    - [ ] Default values
    - [ ] Setting scopes (user/workspace/project)

19. **Performance Settings**
    - [ ] What can be tuned?
    - [ ] Recommended settings for large projects?

## License and Trial

20. **Trial Process Details**
    - [ ] Exact steps to start a trial?
    - [ ] What happens when trial ends?
    - [ ] How to convert to paid?
    - [ ] Cancellation process?

21. **License Management**
    - [ ] How are licenses activated?
    - [ ] Transfer between machines?
    - [ ] Offline mode available?

## General Questions

22. **Installation**
    - [ ] Any special requirements?
    - [ ] Compatibility with VS Code versions?
    - [ ] Cursor IDE specific considerations?

23. **File Organization**
    - [ ] How are OneStream files organized after import?
    - [ ] Naming conventions enforced?
    - [ ] Custom folder structures supported?

24. **Import/Export Process**
    - [ ] Exact file types supported for import?
    - [ ] XML generation process details?
    - [ ] Batch operations?
    - [ ] Size limitations?

25. **Metadata System**
    - [ ] What metadata is tracked?
    - [ ] How is it used?
    - [ ] User-editable fields?

## Missing Technical Details

26. **API/Programmatic Access**
    - [ ] Is there an API?
    - [ ] Command-line interface?
    - [ ] Automation capabilities?

27. **Git Integration Specifics**
    - [ ] Any special Git features?
    - [ ] Merge conflict handling for OneStream files?
    - [ ] Recommended workflows?

28. **Troubleshooting**
    - [ ] Common issues and solutions?
    - [ ] Debug mode available?
    - [ ] Log file locations?

## Additional Information Needed

29. **Please provide any:**
    - [ ] Screenshots of key features
    - [ ] Example workflows
    - [ ] Best practices
    - [ ] Known limitations
    - [ ] Future roadmap items (if shareable)

---

**Note**: For any features that don't exist or aren't applicable, please indicate "N/A" or "Not implemented" so the documentation can be accurate.