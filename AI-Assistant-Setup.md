# AI Assistant Setup (Premium Feature)

Configure AI assistants like Claude, Cursor, and GitHub Copilot to understand your OneStream project structure and development patterns for enhanced code assistance.

## Table of Contents
- [Overview](#overview)
- [Supported AI Assistants](#supported-ai-assistants)
- [Setup Command](#setup-command)
- [Generated Files](#generated-files)
- [Customization](#customization)
- [Best Practices](#best-practices)
- [Examples](#examples)
- [Troubleshooting](#troubleshooting)

## Overview

The AI Assistant Setup feature creates configuration files that help AI coding assistants understand:
- OneStream-specific patterns and constraints
- Project structure and organization
- Business rule types and their purposes
- SQL limitations in OneStream
- Common development workflows
- Testing and deployment procedures

### Benefits
- **Contextual Suggestions**: AI understands OneStream patterns
- **Reduced Errors**: AI knows OneStream constraints
- **Faster Development**: Better code completion
- **Consistent Code**: AI follows project standards
- **Learning Curve**: AI helps with OneStream specifics

## Supported AI Assistants

### Claude (Anthropic)
- **File Created**: `CLAUDE.md`
- **Purpose**: Project context for Claude
- **Usage**: Automatically read when Claude analyzes project

### Cursor IDE
- **File Created**: `.cursorrules`
- **Purpose**: Cursor-specific instructions
- **Usage**: Cursor reads on project open

### GitHub Copilot
- **File Created**: `.github/copilot-instructions.md`
- **Purpose**: Copilot project context
- **Usage**: Enhances Copilot suggestions

### Custom AI Tools
- **File Created**: `.ai/instructions.md`
- **Purpose**: Generic AI assistant instructions
- **Usage**: Reference for any AI tool

## Setup Command

### Running the Setup

**Command**: `OneStream: Setup AI Assistant Documentation`

**Process**:
1. Analyzes project structure
2. Detects OneStream rule types
3. Identifies patterns and conventions
4. Generates AI configuration files
5. Creates example templates

### What Gets Created
```
project-root/
├── CLAUDE.md                    # Claude instructions
├── .cursorrules                 # Cursor configuration
├── .github/
│   └── copilot-instructions.md # Copilot context
└── .ai/
    ├── instructions.md          # Generic AI instructions
    └── templates/               # Code templates
        ├── extender.vb
        ├── finance.vb
        └── connector.vb
```

## Generated Files

### CLAUDE.md Structure

```markdown
# OneStream Project Context for Claude

## Project Overview
This is a OneStream development project containing business rules,
SQL queries, and integration components.

## OneStream Constraints
### SQL Limitations
- Cannot use PRINT statements
- Cannot use GO statements
- All output must be via SELECT
- Queries must be in separate scripts for batch execution

### Business Rule Patterns
- All rules inherit from OneStream base classes
- Use BRApi for OneStream operations
- Error handling via BRApi.ErrorLog
- Context object provides runtime information

## Project Structure
/Extender - Extensibility rules for calculations
/Finance - Financial business rules
/Connector - Data source connectors
/Parser - Data parsing rules
[... detailed folder descriptions ...]

## Development Workflow
1. Pull latest rules from database
2. Make changes locally
3. Test in development environment
4. Generate XML for deployment
5. Import to OneStream

## Common Code Patterns
### Error Handling
```vb
Try
    ' Business logic
Catch ex As Exception
    BRApi.ErrorLog.LogError(si, ex)
End Try
```

### Data Access
```vb
Dim dt As DataTable = BRApi.Database.ExecuteSql(si, sql, args)
```

## Testing Guidelines
- Test with sample data first
- Check error logs after execution
- Validate calculations match expected
- Test edge cases and null values
```

### .cursorrules Structure

```
# Cursor IDE Rules for OneStream Development

## Language Preferences
- Use VB.NET for OneStream business rules
- Use SQL for transformation rules
- Follow OneStream naming conventions

## Code Generation Rules
When generating OneStream business rules:
1. Always include proper imports
2. Use BRApi for all OneStream operations
3. Include error handling
4. Add meaningful comments

## SQL Constraints
IMPORTANT: OneStream SQL has these limitations:
- NO PRINT statements (use SELECT instead)
- NO GO statements (separate scripts)
- Use TOP clause for limiting results
- Always specify database context

## Import Statements
Always include for business rules:
```vb
Imports System
Imports System.Data
Imports System.Collections.Generic
Imports OneStream.Shared.Common
Imports OneStream.Shared.Wcf
Imports OneStream.Shared.Engine
Imports OneStream.Shared.Database
Imports OneStream.Finance.Engine
Imports OneStream.Finance.Database
```

## Error Handling Pattern
Wrap all code in try-catch:
```vb
Try
    ' Your code here
Catch ex As Exception
    Throw ErrorHandler.LogWrite(si, New XFException(si, ex))
End Try
```

## Testing Approach
1. Create test data scenarios
2. Log intermediate results
3. Validate against expected outcomes
4. Check OneStream error logs
```

### copilot-instructions.md Structure

```markdown
# GitHub Copilot Instructions for OneStream

## Project Context
This is a OneStream EPM/CPM platform project with business rules
written primarily in VB.NET and SQL.

## Key Constraints
- SQL: No PRINT or GO statements allowed
- VB.NET: Must inherit from OneStream base classes
- All database operations through BRApi
- Error handling is mandatory

## Code Patterns to Follow

### Business Rule Structure
```vb
Namespace OneStream.BusinessRule.[Type].[Name]
    Public Class MainClass
        Public Function Main(si As SessionInfo, args As Object) As Object
            Try
                ' Implementation
            Catch ex As Exception
                Throw ErrorHandler.LogWrite(si, New XFException(si, ex))
            End Try
        End Function
    End Class
End Namespace
```

### Common Operations
- Data retrieval: BRApi.Database.ExecuteSql
- Member operations: BRApi.Finance.Members
- Data calculations: BRApi.Finance.Calculate
- Logging: BRApi.ErrorLog.LogMessage

## Avoid Generating
- PRINT statements in SQL
- Direct database connections
- Hard-coded credentials
- Synchronous long-running operations
```

## Customization

### Project-Specific Rules

Add custom rules to match your project:

```markdown
## Project-Specific Guidelines

### Naming Conventions
- Extender rules: EXT_[Purpose]
- Finance rules: FIN_[Purpose]
- Connector rules: CON_[DataSource]

### Custom Functions
Use our utility library:
```vb
Dim result = CustomUtils.CalculateVariance(si, actual, budget)
```

### Performance Guidelines
- Limit SQL results to 10000 rows
- Use data buffers for large calculations
- Cache frequently used members
```

### Team Standards

Include team-specific standards:

```markdown
## Team Development Standards

### Code Review Checklist
- [ ] Error handling implemented
- [ ] Comments explain business logic
- [ ] SQL queries optimized
- [ ] No hard-coded values
- [ ] Unit tests created

### Documentation Requirements
- Function purpose and parameters
- Business logic explanation
- Example usage
- Performance considerations
```

### Environment-Specific Settings

Add environment configurations:

```markdown
## Environment Configuration

### Development
- Server: dev.onestream.local
- Test data available
- Debug logging enabled

### Production
- Server: prod.onestream.com
- Real data - handle carefully
- Minimal logging
```

## Best Practices

### 1. Initial Setup
Run the setup command immediately after:
- Creating a new project
- Importing OneStream rules
- Major project restructuring

### 2. Regular Updates
Update AI files when:
- Adding new rule types
- Changing coding standards
- Discovering new patterns
- Learning OneStream constraints

### 3. Team Collaboration
- Share AI configuration files in Git
- Document team conventions
- Update based on code reviews
- Include lessons learned

### 4. Iterative Improvement
```
1. Generate initial AI files
2. Use AI assistant for development
3. Note where AI makes mistakes
4. Update instructions to prevent
5. Regenerate and test
```

## Examples

### Example 1: Extender Rule with AI Assistance

**AI Prompt**: "Create an extender rule to calculate variance"

**AI Response (with proper context)**:
```vb
Namespace OneStream.BusinessRule.Extender.VarianceCalculator
    Public Class MainClass
        Public Function Main(si As SessionInfo, args As ExtenderArgs) As Object
            Try
                Select Case args.FunctionType
                    Case ExtenderFunctionType.Calculate
                        ' Get actual and budget values
                        Dim actual As Decimal = BRApi.Finance.Data.GetDataCellValue(si, "A#Actual")
                        Dim budget As Decimal = BRApi.Finance.Data.GetDataCellValue(si, "A#Budget")
                        
                        ' Calculate variance
                        Dim variance As Decimal = actual - budget
                        
                        ' Store result
                        BRApi.Finance.Data.SetDataCellValue(si, "A#Variance", variance)
                        
                        ' Log completion
                        BRApi.ErrorLog.LogMessage(si, "Variance calculated successfully")
                        
                        Return Nothing
                End Select
            Catch ex As Exception
                Throw ErrorHandler.LogWrite(si, New XFException(si, ex))
            End Try
        End Function
    End Class
End Namespace
```

### Example 2: SQL Query with Constraints

**AI Prompt**: "Write a query to check rule execution history"

**AI Response (understanding OneStream SQL limits)**:
```sql
-- OneStream compatible query (no PRINT or GO statements)
SELECT TOP 100
    RuleName,
    ExecutionTime,
    Duration,
    Status,
    ErrorMessage
FROM BusinessRuleExecutionLog
WHERE ExecutionTime >= DATEADD(day, -7, GETDATE())
ORDER BY ExecutionTime DESC

-- To see results in OneStream:
-- Execute and results will be returned as dataset
```

### Example 3: Error Handling Pattern

**AI Prompt**: "Add error handling to this calculation"

**AI Response (with OneStream patterns)**:
```vb
Try
    ' Start performance timer
    Dim sw As New Stopwatch()
    sw.Start()
    
    ' Your calculation logic
    Dim result As Decimal = PerformCalculation(si, args)
    
    ' Log success with timing
    sw.Stop()
    BRApi.ErrorLog.LogMessage(si, $"Calculation completed in {sw.ElapsedMilliseconds}ms")
    
    Return result
    
Catch ex As XFException
    ' OneStream exceptions - rethrow
    Throw
    
Catch ex As Exception
    ' Unexpected exceptions - wrap and throw
    Dim message As String = $"Calculation failed: {ex.Message}"
    BRApi.ErrorLog.LogError(si, message, ex)
    Throw ErrorHandler.LogWrite(si, New XFException(si, message, ex))
    
Finally
    ' Cleanup if needed
    If sw IsNot Nothing Then sw.Stop()
End Try
```

## Troubleshooting

### AI Not Using Context

**Problem**: AI ignores OneStream constraints

**Solutions**:
1. Ensure AI files are in project root
2. Restart IDE after creating files
3. Reference files in AI prompt
4. Update to latest AI extension version

### Incorrect Code Patterns

**Problem**: AI generates invalid OneStream code

**Solutions**:
1. Add specific examples to instructions
2. Include "avoid" patterns explicitly
3. Provide correct pattern templates
4. Update after each discovered issue

### Performance Issues

**Problem**: AI suggestions are slow

**Solutions**:
1. Reduce instruction file size
2. Focus on essential patterns
3. Use templates instead of examples
4. Clear AI cache periodically

### Team Inconsistency

**Problem**: Different AI behaviors across team

**Solutions**:
1. Standardize AI configuration files
2. Version control AI files
3. Regular team sync meetings
4. Document AI usage guidelines

## Advanced Configuration

### Custom Templates

Create templates for common patterns:

```vb
' Template: Custom Calculation Rule
Namespace OneStream.BusinessRule.Finance.{RuleName}
    Public Class MainClass
        Private Const RULE_NAME As String = "{RuleName}"
        
        Public Function Main(si As SessionInfo, args As FinanceRuleArgs) As Object
            Dim sw As New Stopwatch()
            sw.Start()
            
            Try
                ' Log start
                LogMessage(si, $"Starting {RULE_NAME}")
                
                ' {TODO: Add calculation logic}
                
                ' Log completion
                LogMessage(si, $"Completed {RULE_NAME} in {sw.ElapsedMilliseconds}ms")
                
                Return Nothing
                
            Catch ex As Exception
                LogError(si, $"Error in {RULE_NAME}", ex)
                Throw
            Finally
                sw.Stop()
            End Try
        End Function
        
        Private Sub LogMessage(si As SessionInfo, message As String)
            BRApi.ErrorLog.LogMessage(si, $"[{RULE_NAME}] {message}")
        End Sub
        
        Private Sub LogError(si As SessionInfo, message As String, ex As Exception)
            BRApi.ErrorLog.LogError(si, $"[{RULE_NAME}] {message}", ex)
        End Sub
    End Class
End Namespace
```

### Conditional Instructions

Add environment-specific instructions:

```markdown
## Conditional Patterns

### If Development Environment
- Use verbose logging
- Include debug breakpoints
- Generate test data
- Skip performance optimizations

### If Production Environment
- Minimal logging only
- No debug code
- Validate all inputs
- Optimize for performance
```

---

**Related Documentation**
- [Premium Features](Premium-Features) - Overview of premium capabilities
- [Configuration Guide](Configuration-Guide) - Detailed configuration options
- [Git Integration](Git-Integration) - Version control for AI files