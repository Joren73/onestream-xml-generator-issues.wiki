# API Reference

Technical reference for the OneStream Code Utility extension API, including commands, events, and programmatic interfaces.

## Table of Contents
- [Extension API](#extension-api)
- [Command API](#command-api)
- [Event API](#event-api)
- [File System API](#file-system-api)
- [Metadata API](#metadata-api)
- [Connection API](#connection-api)
- [Query API](#query-api)
- [Error Handling](#error-handling)
- [Types and Interfaces](#types-and-interfaces)

## Extension API

### Activation

```typescript
// Extension activation
export function activate(context: vscode.ExtensionContext) {
    // Extension initialization
    const onestream = new OneStreamExtension(context);
    
    // Register commands
    registerCommands(context, onestream);
    
    // Initialize providers
    initializeProviders(context, onestream);
    
    // Return public API
    return {
        version: onestream.version,
        api: onestream.getAPI()
    };
}

// Extension deactivation
export function deactivate() {
    // Cleanup resources
    OneStreamExtension.dispose();
}
```

### Public API Access

```typescript
// Get extension API
const onestream = vscode.extensions.getExtension('onpointepm.onestream-code-utility');
const api = await onestream.activate();

// API usage
const rules = await api.getRules();
const connections = await api.getConnections();
```

## Command API

### Command Registration

```typescript
interface Command {
    id: string;
    title: string;
    handler: (...args: any[]) => Promise<void>;
    enablement?: string;
}
```

### Available Commands

#### Free Commands

```typescript
// Import commands
vscode.commands.executeCommand('onestream.importFiles', {
    files?: string[],
    targetFolder?: string,
    options?: ImportOptions
});

vscode.commands.executeCommand('onestream.importFromClipboard');

// Export commands
vscode.commands.executeCommand('onestream.generateXml', {
    files: string[],
    outputPath?: string,
    options?: ExportOptions
});

// Project setup
vscode.commands.executeCommand('onestream.setupFolderStructure');
vscode.commands.executeCommand('onestream.updateGitignore');

// Metadata commands
vscode.commands.executeCommand('onestream.editMetadata', {
    file: string
});

vscode.commands.executeCommand('onestream.checkMetadata');
```

#### Premium Commands

```typescript
// SQL commands
vscode.commands.executeCommand('onestream.openSqlEditor');
vscode.commands.executeCommand('onestream.executeQuery', {
    query: string,
    database?: string
});

// Error log commands
vscode.commands.executeCommand('onestream.viewErrorLogs', {
    filter?: ErrorLogFilter
});

// Sync commands
vscode.commands.executeCommand('onestream.pullAllRules');
vscode.commands.executeCommand('onestream.pullSelectedRules', {
    rules: string[]
});
vscode.commands.executeCommand('onestream.checkSyncStatus');

// Connection commands
vscode.commands.executeCommand('onestream.addConnection', {
    connection: ConnectionConfig
});
```

### Command Parameters

```typescript
interface ImportOptions {
    organizeByType?: boolean;
    createMetadata?: boolean;
    skipEncrypted?: boolean;
    backupExisting?: boolean;
}

interface ExportOptions {
    format?: 'xml' | 'zip';
    includeMetadata?: boolean;
    validateXml?: boolean;
    formatXml?: boolean;
}

interface ErrorLogFilter {
    username?: string;
    level?: number;
    startDate?: Date;
    endDate?: Date;
    limit?: number;
}

interface ConnectionConfig {
    name: string;
    baseUrl: string;
    application: string;
    bearerToken: string;
    environment?: 'development' | 'test' | 'production';
}
```

## Event API

### Event Subscription

```typescript
// Subscribe to events
const api = await onestream.activate();

// File events
api.onDidImportFiles((event: ImportEvent) => {
    console.log(`Imported ${event.files.length} files`);
});

api.onDidExportXml((event: ExportEvent) => {
    console.log(`Exported to ${event.outputPath}`);
});

// Connection events
api.onDidChangeConnection((event: ConnectionChangeEvent) => {
    console.log(`Switched to ${event.connection.name}`);
});

// Sync events
api.onDidSyncRules((event: SyncEvent) => {
    console.log(`Synced ${event.rules.length} rules`);
});
```

### Event Types

```typescript
interface ImportEvent {
    files: string[];
    timestamp: Date;
    success: boolean;
    errors?: string[];
}

interface ExportEvent {
    files: string[];
    outputPath: string;
    format: 'xml' | 'zip';
    timestamp: Date;
}

interface ConnectionChangeEvent {
    previous?: Connection;
    connection: Connection;
    reason: 'manual' | 'automatic' | 'token-refresh';
}

interface SyncEvent {
    rules: RuleInfo[];
    action: 'pull' | 'push' | 'check';
    timestamp: Date;
    conflicts?: ConflictInfo[];
}
```

## File System API

### File Operations

```typescript
class OneStreamFileSystem {
    // Read operations
    async readRule(path: string): Promise<Rule>;
    async listRules(folder?: string): Promise<Rule[]>;
    async getRuleType(path: string): Promise<RuleType>;
    
    // Write operations
    async writeRule(path: string, content: string, metadata?: RuleMetadata): Promise<void>;
    async deleteRule(path: string): Promise<void>;
    async moveRule(from: string, to: string): Promise<void>;
    
    // Bulk operations
    async importXml(xmlPath: string, options?: ImportOptions): Promise<ImportResult>;
    async exportXml(files: string[], outputPath: string, options?: ExportOptions): Promise<void>;
}
```

### File Types

```typescript
enum RuleType {
    Extender = 'Extender',
    Finance = 'Finance',
    Connector = 'Connector',
    Parser = 'Parser',
    DashboardExtender = 'DashboardExtender',
    DashboardDataSet = 'DashboardDataSet',
    SmartIntegrationFunction = 'SmartIntegrationFunction',
    TransformationRule = 'TransformationRule',
    ConditionalRule = 'ConditionalRule',
    CubeViewExtender = 'CubeViewExtender'
}

interface Rule {
    name: string;
    type: RuleType;
    path: string;
    content: string;
    metadata: RuleMetadata;
    isEncrypted: boolean;
    lastModified: Date;
}
```

## Metadata API

### Metadata Management

```typescript
class MetadataManager {
    // CRUD operations
    async getMetadata(ruleName: string): Promise<RuleMetadata>;
    async setMetadata(ruleName: string, metadata: RuleMetadata): Promise<void>;
    async updateMetadata(ruleName: string, updates: Partial<RuleMetadata>): Promise<void>;
    async deleteMetadata(ruleName: string): Promise<void>;
    
    // Bulk operations
    async getAllMetadata(): Promise<Map<string, RuleMetadata>>;
    async checkMetadata(): Promise<MetadataCheckResult>;
    async repairMetadata(): Promise<void>;
    
    // Reports
    async generateReport(format: 'json' | 'csv' | 'html'): Promise<string>;
}
```

### Metadata Types

```typescript
interface RuleMetadata {
    path: string;
    type: RuleType;
    businessRuleType: string;
    lastModified: Date;
    author?: string;
    description?: string;
    accessGroup?: string;
    maintenanceGroup?: string;
    isGlobal?: boolean;
    businessRuleLanguageType?: 'VisualBasic' | 'CSharp';
    referencedAssemblies?: string[];
    syncStatus?: 'unknown' | 'inSync' | 'outOfSync' | 'localOnly';
    pullTimestamp?: Date;
    customFields?: Record<string, any>;
}

interface MetadataCheckResult {
    total: number;
    valid: number;
    missing: number;
    corrupted: number;
    details: MetadataIssue[];
}
```

## Connection API

### Connection Management

```typescript
class ConnectionManager {
    // Connection operations
    async addConnection(config: ConnectionConfig): Promise<Connection>;
    async updateConnection(id: string, updates: Partial<ConnectionConfig>): Promise<void>;
    async deleteConnection(id: string): Promise<void>;
    async testConnection(id: string): Promise<ConnectionTestResult>;
    
    // Active connection
    async getActiveConnection(): Promise<Connection | null>;
    async setActiveConnection(id: string): Promise<void>;
    
    // Token management
    async refreshToken(id: string, token: string): Promise<void>;
    async validateToken(id: string): Promise<boolean>;
    
    // List operations
    async listConnections(): Promise<Connection[]>;
    async getConnection(id: string): Promise<Connection>;
}
```

### Connection Types

```typescript
interface Connection {
    id: string;
    name: string;
    baseUrl: string;
    application: string;
    environment?: string;
    isActive: boolean;
    created: Date;
    lastUsed?: Date;
    tokenExpiry?: Date;
    settings?: ConnectionSettings;
}

interface ConnectionSettings {
    timeout?: number;
    retryAttempts?: number;
    database?: string;
    enableCache?: boolean;
}

interface ConnectionTestResult {
    success: boolean;
    latency?: number;
    serverVersion?: string;
    error?: string;
}
```

## Query API

### SQL Execution

```typescript
class QueryExecutor {
    // Query execution
    async executeQuery(query: string, options?: QueryOptions): Promise<QueryResult>;
    async executeScript(script: string, options?: QueryOptions): Promise<QueryResult[]>;
    
    // Schema operations
    async getSchema(database?: string): Promise<SchemaInfo>;
    async getTables(database?: string): Promise<TableInfo[]>;
    async getColumns(table: string, database?: string): Promise<ColumnInfo[]>;
    
    // Query management
    async saveQuery(name: string, query: string): Promise<void>;
    async loadQuery(name: string): Promise<string>;
    async listSavedQueries(): Promise<SavedQuery[]>;
}
```

### Query Types

```typescript
interface QueryOptions {
    database?: string;
    timeout?: number;
    maxRows?: number;
    includeMetadata?: boolean;
}

interface QueryResult {
    columns: ColumnInfo[];
    rows: any[];
    rowCount: number;
    executionTime: number;
    messages?: string[];
}

interface SchemaInfo {
    database: string;
    tables: TableInfo[];
    views: ViewInfo[];
    procedures: ProcedureInfo[];
}

interface TableInfo {
    name: string;
    schema: string;
    columns: ColumnInfo[];
    rowCount?: number;
}

interface ColumnInfo {
    name: string;
    dataType: string;
    nullable: boolean;
    maxLength?: number;
    isPrimaryKey?: boolean;
}
```

## Error Handling

### Error Types

```typescript
class OneStreamError extends Error {
    code: ErrorCode;
    details?: any;
    
    constructor(message: string, code: ErrorCode, details?: any) {
        super(message);
        this.code = code;
        this.details = details;
    }
}

enum ErrorCode {
    // Connection errors
    CONNECTION_FAILED = 'CONNECTION_FAILED',
    TOKEN_EXPIRED = 'TOKEN_EXPIRED',
    UNAUTHORIZED = 'UNAUTHORIZED',
    
    // File errors
    FILE_NOT_FOUND = 'FILE_NOT_FOUND',
    INVALID_XML = 'INVALID_XML',
    ENCRYPTION_ERROR = 'ENCRYPTION_ERROR',
    
    // Query errors
    QUERY_TIMEOUT = 'QUERY_TIMEOUT',
    QUERY_SYNTAX_ERROR = 'QUERY_SYNTAX_ERROR',
    DATABASE_ERROR = 'DATABASE_ERROR',
    
    // Sync errors
    SYNC_CONFLICT = 'SYNC_CONFLICT',
    SYNC_FAILED = 'SYNC_FAILED',
    
    // General errors
    INVALID_PARAMETER = 'INVALID_PARAMETER',
    OPERATION_CANCELLED = 'OPERATION_CANCELLED',
    UNKNOWN_ERROR = 'UNKNOWN_ERROR'
}
```

### Error Handling Patterns

```typescript
// Try-catch pattern
try {
    const result = await api.executeQuery(query);
    // Handle result
} catch (error) {
    if (error instanceof OneStreamError) {
        switch (error.code) {
            case ErrorCode.TOKEN_EXPIRED:
                // Refresh token
                break;
            case ErrorCode.QUERY_TIMEOUT:
                // Retry with longer timeout
                break;
            default:
                // Generic error handling
        }
    }
}

// Promise pattern
api.pullAllRules()
    .then(result => {
        // Handle success
    })
    .catch(error => {
        // Handle error
    });

// Event-based error handling
api.onError((error: OneStreamError) => {
    console.error(`Error: ${error.message}`, error.details);
});
```

## Types and Interfaces

### Complete Type Definitions

```typescript
// Main namespace
namespace OneStream {
    // Core types
    export interface Extension {
        version: string;
        api: API;
        commands: CommandRegistry;
        providers: ProviderRegistry;
    }
    
    export interface API {
        // File operations
        files: OneStreamFileSystem;
        
        // Metadata operations
        metadata: MetadataManager;
        
        // Connection operations
        connections: ConnectionManager;
        
        // Query operations (premium)
        queries?: QueryExecutor;
        
        // Event emitters
        events: EventEmitter;
    }
    
    // Configuration types
    export interface Configuration {
        core: CoreSettings;
        import: ImportSettings;
        export: ExportSettings;
        metadata: MetadataSettings;
        sql?: SqlSettings;
        errorLog?: ErrorLogSettings;
        sync?: SyncSettings;
        connection?: ConnectionSettings;
        license?: LicenseSettings;
    }
    
    // Provider types
    export interface TreeDataProvider {
        getTreeItem(element: TreeItem): TreeItem;
        getChildren(element?: TreeItem): Promise<TreeItem[]>;
        refresh(): void;
    }
    
    export interface DocumentProvider {
        provideTextDocumentContent(uri: Uri): Promise<string>;
    }
    
    export interface CompletionProvider {
        provideCompletionItems(
            document: TextDocument,
            position: Position,
            token: CancellationToken
        ): Promise<CompletionItem[]>;
    }
}
```

### Extension Points

```typescript
// Custom rule type registration
interface CustomRuleType {
    name: string;
    fileExtension: string;
    folder: string;
    icon?: string;
    handler?: RuleHandler;
}

// Rule handler interface
interface RuleHandler {
    import(content: string): Promise<Rule>;
    export(rule: Rule): Promise<string>;
    validate(rule: Rule): ValidationResult;
}

// Validation result
interface ValidationResult {
    valid: boolean;
    errors?: ValidationError[];
    warnings?: ValidationWarning[];
}
```

### Utility Types

```typescript
// Result types
type Result<T> = Success<T> | Failure;

interface Success<T> {
    success: true;
    data: T;
}

interface Failure {
    success: false;
    error: OneStreamError;
}

// Async types
type AsyncResult<T> = Promise<Result<T>>;

// Event types
type EventHandler<T> = (event: T) => void;
type AsyncEventHandler<T> = (event: T) => Promise<void>;

// Disposable pattern
interface Disposable {
    dispose(): void;
}
```

## Usage Examples

### Example 1: Import and Process Rules

```typescript
async function importAndProcessRules() {
    const api = await getOneStreamAPI();
    
    // Import XML file
    const importResult = await api.files.importXml('./rules.xml', {
        organizeByType: true,
        createMetadata: true
    });
    
    // Process imported rules
    for (const rule of importResult.rules) {
        // Update metadata
        await api.metadata.updateMetadata(rule.name, {
            author: 'Development Team',
            description: 'Imported from production'
        });
        
        // Check sync status
        const status = await api.connections.checkSyncStatus(rule.name);
        console.log(`${rule.name}: ${status}`);
    }
}
```

### Example 2: Execute Query with Error Handling

```typescript
async function executeQuerySafely(query: string) {
    const api = await getOneStreamAPI();
    
    try {
        const result = await api.queries.executeQuery(query, {
            timeout: 60000,
            maxRows: 1000
        });
        
        // Process results
        console.log(`Retrieved ${result.rowCount} rows`);
        return result;
        
    } catch (error) {
        if (error.code === ErrorCode.QUERY_TIMEOUT) {
            // Retry with longer timeout
            return await api.queries.executeQuery(query, {
                timeout: 120000
            });
        }
        throw error;
    }
}
```

### Example 3: Monitor Sync Status

```typescript
async function monitorSyncStatus() {
    const api = await getOneStreamAPI();
    
    // Subscribe to sync events
    api.events.on('syncStatusChanged', async (event) => {
        if (event.status === 'outOfSync') {
            // Automatically pull updates
            await api.commands.execute('onestream.pullSelectedRules', {
                rules: [event.ruleName]
            });
        }
    });
    
    // Periodic sync check
    setInterval(async () => {
        const status = await api.commands.execute('onestream.checkSyncStatus');
        console.log(`Sync check: ${status.inSync}/${status.total} rules in sync`);
    }, 300000); // Every 5 minutes
}
```

---

**Related Documentation**
- [Commands Reference](Commands-Reference) - Command usage
- [Configuration Guide](Configuration-Guide) - API configuration
- [Premium Features](Premium-Features) - Premium API features