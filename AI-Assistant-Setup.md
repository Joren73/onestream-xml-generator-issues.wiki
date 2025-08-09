# AI Assistant Setup (Premium Feature)

Configure AI assistants to better understand OneStream development patterns and constraints.

## Table of Contents
- [Overview](#overview)
- [Setup Process](#setup-process)
- [Generated Files](#generated-files)
- [Supported AI Tools](#supported-ai-tools)
- [Customization](#customization)
- [Best Practices](#best-practices)

## Overview

The AI Assistant Setup feature creates configuration files that help AI coding assistants understand OneStream-specific patterns, SQL constraints, and development workflows.

### Purpose
- Provide context about OneStream development patterns
- Document SQL limitations (no PRINT/GO statements)
- Explain business rule structure and conventions
- Help AI assistants generate compatible code
- Reduce errors from AI-generated suggestions

## Setup Process

### Running the Setup

**Command**: `OneStream: Setup AI Assistant Documentation`

Creates AI assistant configuration files in your project.

### Process
1. Run command from Command Palette
2. Extension generates template files
3. Files created in project root
4. Customize as needed for your project

### What Gets Created

Two configuration files are generated:

1. **CLAUDE.md** - Instructions for AI assistants
2. **.cursorrules** - Cursor IDE specific rules

Both files are templates that can be customized.

## Generated Files

### CLAUDE.md Structure

The CLAUDE.md file contains:
- Project context and overview
- OneStream-specific constraints
- SQL limitations and requirements
- Business rule patterns
- Common code snippets
- Development workflows

### .cursorrules Structure

The .cursorrules file includes:
- Cursor IDE specific instructions
- Code generation rules
- OneStream patterns
- Language preferences

### File Contents

Both files include information about:
- **SQL Constraints**: No PRINT or GO statements
- **Output Requirements**: All results via SELECT
- **Business Rule Structure**: VB.NET/C# patterns
- **Error Handling**: OneStream-specific approaches
- **API Usage**: BRApi patterns and methods

## Supported AI Tools

### Primary Support
- **Claude (Anthropic)**: Full support via CLAUDE.md
- **Cursor IDE**: Native support via .cursorrules
- **GitHub Copilot**: Uses CLAUDE.md for context

### How It Works
- AI tools read these files automatically
- Provides context for better code suggestions
- Helps avoid common OneStream errors
- Improves accuracy of generated code

## Customization

### Editing Templates

The generated files are templates that should be customized:

1. **Add Project-Specific Information**
   - Your naming conventions
   - Team coding standards
   - Project-specific patterns

2. **Include Examples**
   - Common queries used in your project
   - Typical business rule patterns
   - Error handling approaches

3. **Document Constraints**
   - Additional SQL limitations discovered
   - OneStream version-specific features
   - Performance considerations

### Example Customizations

```markdown
# Project-Specific Rules

## Our Naming Conventions
- Extender rules: EXT_[Purpose]
- Finance rules: FIN_[Purpose]
- All rules use PascalCase

## Common Patterns
- Always use Try-Catch blocks
- Log errors with BRApi.ErrorLog
- Use data buffers for large operations

## SQL Guidelines
- Always use TOP clause for development
- Avoid SELECT * in production
- Remember: No PRINT or GO statements
```

## Best Practices

### Initial Setup
- Run setup immediately after creating project
- Review generated files before using AI assistants
- Customize templates for your team

### Maintenance
- Update when discovering new patterns
- Add examples of problematic code
- Document workarounds for limitations

### Team Collaboration
- Share customized files via Git
- Maintain consistent AI instructions
- Update based on team feedback

### Usage Tips

1. **Keep Files Current**
   - Update when OneStream patterns change
   - Add new SQL constraints discovered
   - Include lessons learned

2. **Be Specific**
   - Provide concrete examples
   - Document exact error messages
   - Include working code snippets

3. **Test AI Suggestions**
   - Verify generated code follows rules
   - Test SQL queries for constraints
   - Check error handling patterns

## Examples

### How AI Assistance Improves

#### Without Setup
AI might generate:
```sql
PRINT 'Starting process'
GO
SELECT * FROM BusinessRule
GO
```

#### With Setup
AI generates:
```sql
-- Use SELECT for output (no PRINT in OneStream)
SELECT 'Starting process' as Status

-- Single query without GO statements
SELECT * FROM BusinessRule
```

### Business Rule Patterns

The setup helps AI understand:
```vb
' Correct OneStream pattern
Try
    Dim result = BRApi.Database.ExecuteSql(si, sql, args)
    Return result
Catch ex As Exception
    BRApi.ErrorLog.LogError(si, ex)
    Throw
End Try
```

## Troubleshooting

### Common Issues

#### AI Not Using Context
**Problem**: AI ignores OneStream constraints

**Solution**:
- Ensure files are in project root
- Restart IDE after creating files
- Explicitly reference constraints in prompts

#### Incorrect Patterns
**Problem**: AI still generates invalid code

**Solution**:
- Add more specific examples to files
- Include "avoid" patterns explicitly
- Update with each discovered issue

## Limitations

- Files are templates only - customization required
- Cannot enforce rules, only provide guidance
- AI behavior varies by tool and model
- Manual verification still necessary

---

**Related Documentation**
- [Premium Features](Premium-Features) - Overview of premium capabilities
- [SQL Query Editor](SQL-Query-Editor) - SQL constraints details
- [Configuration Guide](Configuration-Guide) - Extension settings