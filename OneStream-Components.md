# OneStream Components Guide

## Understanding OneStream Business Rules and Components

This guide explains what each OneStream component type does, when to use it, and how they interact within the OneStream platform.

## Table of Contents
- [Overview](#overview)
- [Business Rule Types](#business-rule-types)
- [Component Interactions](#component-interactions)
- [Deployment Process](#deployment-process)
- [Best Practices](#best-practices)
- [Common Patterns](#common-patterns)
- [Troubleshooting Guide](#troubleshooting-guide)

## Overview

OneStream uses a component-based architecture where different types of business rules handle specific aspects of the financial consolidation and reporting process. When you export files from this extension and import them into OneStream, you're deploying executable code that runs within the OneStream platform.

### Key Concepts

- **Business Rules**: Custom code (VB.NET or C#) that extends OneStream functionality
- **XML Packages**: Deployment format for moving rules between environments
- **Assemblies**: Compiled .NET libraries for complex functionality
- **Metadata**: Configuration that defines how rules behave

## Business Rule Types

### 1. Finance Rules
**Purpose**: Core financial calculations and consolidation logic

**What They Do**:
- Calculate financial metrics
- Perform currency translations
- Execute consolidation eliminations
- Handle inter-company transactions
- Custom allocation logic
- Financial ratio calculations

**When They Run**:
- During consolidation process
- On-demand calculations
- Data form events

**Common Use Cases**:
```vb
' Example: Calculate EBITDA
If api.Entity.GetEntityType() = EntityType.Base Then
    Dim revenue = api.Data.GetDataCell("A#Revenue")
    Dim opex = api.Data.GetDataCell("A#OperatingExpenses")
    Dim ebitda = revenue - opex
    api.Data.SetDataCell("A#EBITDA", ebitda)
End If
```

**Interactions**:
- Can call other Finance rules
- Access cube data
- Trigger calculations
- Write to database

### 2. Extender Rules
**Purpose**: General-purpose extensibility for any OneStream functionality

**What They Do**:
- Custom dashboard components
- Specialized data processing
- Integration with external systems
- Custom reports
- Workflow automation
- User interface enhancements

**When They Run**:
- Dashboard/report execution
- Scheduled tasks
- User-triggered events
- Workflow steps

**Common Use Cases**:
```vb
' Example: Export data to external system
Select Case args.FunctionType
    Case ExtenderFunctionType.ExecuteDataMgmtBusinessRuleStep
        ' Export data to CSV
        Dim data = BRApi.Finance.Data.GetDataBufferUsingFormula(...)
        Dim csv = ConvertToCSV(data)
        BRApi.FileSystem.SendFile(csv, "export.csv")
End Select
```

**Interactions**:
- Most versatile rule type
- Can interact with all OneStream APIs
- Call external web services
- Access file system
- Trigger other rules

### 3. Connector Rules
**Purpose**: Define how to connect to and extract data from source systems

**What They Do**:
- Connect to external databases
- Define SQL queries for data extraction
- Map source system fields
- Handle authentication
- Manage connection pooling

**When They Run**:
- During data import workflows
- Scheduled import jobs
- Manual import triggers

**Common Use Cases**:
```vb
' Example: Connect to SQL Server source
Select Case args.ActionType
    Case ConnectorActionTypes.GetConnectionString
        Return "Server=srv01;Database=ERP;Trusted_Connection=yes;"
    
    Case ConnectorActionTypes.GetDataTable
        Dim sql = "SELECT * FROM GLTransactions WHERE Period=@Period"
        Return api.Parser.GetDataTableFromSource(sql)
End Select
```

**Interactions**:
- Work with Parser rules
- Feed Transformation rules
- Connect to external databases
- Handle credentials securely

### 4. Parser Rules
**Purpose**: Parse and validate incoming data from source systems

**What They Do**:
- Parse complex file formats (CSV, XML, JSON, fixed-width)
- Validate data quality
- Transform data structures
- Handle special characters
- Apply business logic during import

**When They Run**:
- After Connector retrieves data
- During file import process
- Before transformation stage

**Common Use Cases**:
```vb
' Example: Parse custom file format
Select Case args.ActionType
    Case ParserActionTypes.ParseLine
        Dim fields = args.Line.Split("|"c)
        args.Fields.Account = fields(0)
        args.Fields.Amount = Decimal.Parse(fields(1))
        args.Fields.Entity = fields(2)
End Select
```

**Interactions**:
- Receives data from Connectors
- Passes parsed data to Transformation
- Can reject invalid records
- Logs parsing errors

### 5. Transformation Rules
**Purpose**: Map and transform source data to OneStream dimensions

**What They Do**:
- Map source codes to OneStream members
- Perform data type conversions
- Apply conditional logic
- Handle unmapped items
- Complex many-to-one mappings

**When They Run**:
- After parsing, before loading
- During import workflow
- Can be tested independently

**Common Use Cases**:
```sql
-- SQL Transformation Rule Example
CASE 
    WHEN SourceAccount LIKE '4%' THEN 'A#Revenue'
    WHEN SourceAccount LIKE '5%' THEN 'A#COGS'
    WHEN SourceAccount LIKE '6%' THEN 'A#OpEx'
    ELSE 'A#Unknown'
END
```

**Interactions**:
- Receives parsed data
- Outputs mapped data
- Can call Conditional rules
- Updates transformation tables

### 6. Conditional Rules
**Purpose**: Complex transformation logic that can't be handled by simple mappings

**What They Do**:
- Multi-field transformations
- Lookups against OneStream data
- Complex if-then-else logic
- Calculate derived values
- Skip or modify records conditionally

**When They Run**:
- Called from Transformation rules
- During import process

**Common Use Cases**:
```vb
' Example: Derive UD1 based on Account and Entity
If sourceAccount.StartsWith("4") And sourceEntity = "US01" Then
    Return "UD1#Product_A"
ElseIf sourceAccount.StartsWith("5") And sourceEntity = "UK01" Then
    Return "UD1#Product_B"
Else
    Return "UD1#None"
End If
```

### 7. Dashboard Extender Rules
**Purpose**: Create custom dashboard components and data adapters

**What They Do**:
- Custom grid data sources
- Chart data preparation
- Dashboard parameter handling
- Interactive components
- Custom visualizations

**When They Run**:
- When dashboard loads
- On user interaction
- Parameter changes
- Refresh triggers

**Common Use Cases**:
```vb
' Example: Custom data adapter for dashboard grid
Case DashboardExtenderFunctionType.GetDataSetForAdapter
    Dim sql = "SELECT * FROM CustomTable WHERE Year=|!Year!|"
    Dim dt = api.Sql.GetDataTable(sql)
    Return dt
```

**Interactions**:
- Provides data to dashboards
- Handles user events
- Can update data
- Integrates with parameters

### 8. Dashboard DataSet Rules
**Purpose**: Define reusable data sets for dashboards and reports

**What They Do**:
- Create named data sets
- SQL query definitions
- Parameter handling
- Data caching
- Cross-dashboard data sharing

**When They Run**:
- Dashboard/report load
- On-demand refresh
- Scheduled updates

### 9. Smart Integration Functions
**Purpose**: Advanced integration scenarios and complex workflows

**What They Do**:
- REST API endpoints
- Complex workflow orchestration
- Multi-step processes
- External system integration
- Custom web services

**When They Run**:
- API calls
- Scheduled jobs
- Workflow triggers
- External requests

### 10. Event Handler Rules

#### Data Quality Event Handler
**Purpose**: Validate data during consolidation

**What They Do**:
- Check data quality
- Enforce business rules
- Generate validation reports
- Prevent invalid consolidations

#### Transformation Event Handler  
**Purpose**: Custom logic during import process

**What They Do**:
- Pre/post import processing
- Custom validations
- Error handling
- Logging

#### Data Management Event Handler
**Purpose**: Workflow and process automation

**What They Do**:
- Workflow step execution
- Process orchestration
- Notifications
- Approvals

## Component Interactions

### Data Flow Architecture

```
External System
     ↓
[Connector Rule] - Connects and extracts
     ↓
[Parser Rule] - Parses and validates
     ↓
[Transformation Rule] - Maps to OneStream
     ↓
[Conditional Rule] - Complex logic (optional)
     ↓
OneStream Stage Tables
     ↓
[Event Handlers] - Validation
     ↓
OneStream Cubes
     ↓
[Finance Rules] - Calculations
     ↓
[Dashboard Rules] - Reporting
```

### Rule Calling Hierarchy

1. **Finance Rules** can call:
   - Other Finance rules
   - Extender rules
   - Cannot directly call import rules

2. **Extender Rules** can call:
   - Any other rule type
   - External services
   - Most versatile

3. **Import Rules** (Connector, Parser, Transformation):
   - Work in sequence
   - Limited cross-calling
   - Focus on data pipeline

4. **Dashboard Rules**:
   - Can call Extender rules
   - Access Finance rules
   - Read-only typically

## Deployment Process

### 1. Development Workflow
```
Local Development (VS Code/Cursor)
     ↓
Generate XML Package (this extension)
     ↓
Import to Development Environment
     ↓
Test and Validate
     ↓
Export from Development
     ↓
Import to Test/Production
```

### 2. XML Package Structure
When you generate XML, it creates:

```xml
<OneStreamXF>
  <extensibilityRules>
    <!-- Extender rules -->
  </extensibilityRules>
  <financeRules>
    <!-- Finance rules -->
  </financeRules>
  <dataSources>
    <!-- Connector and Parser rules -->
  </dataSources>
  <transformationRules>
    <!-- Transformation and Conditional rules -->
  </transformationRules>
</OneStreamXF>
```

### 3. Import Process in OneStream

1. **Load XML**: OneStream parses the XML file
2. **Validation**: Checks syntax and dependencies
3. **Compilation**: Compiles VB/C# code
4. **Deployment**: Stores in OneStream database
5. **Activation**: Rules become available for use

### 4. What Happens During Import

- **New Rules**: Created in target environment
- **Existing Rules**: Overwritten (with warning)
- **Dependencies**: Must exist or import fails
- **Compilation**: Errors prevent import
- **Security**: Respects OneStream permissions

## Best Practices

### 1. Rule Organization

**DO**:
- One rule per file
- Clear naming conventions
- Group related rules in folders
- Document purpose in comments

**DON'T**:
- Mix rule types in one file
- Use generic names
- Hard-code environment-specific values

### 2. Version Control

**DO**:
- Use Git for all rules
- Commit before major changes
- Tag releases
- Document changes

**DON'T**:
- Edit directly in production
- Skip testing
- Forget to pull latest changes

### 3. Performance Considerations

**Finance Rules**:
- Minimize database calls
- Use api.Data.Calculate for bulk operations
- Cache frequently used data

**Import Rules**:
- Batch operations when possible
- Use appropriate data types
- Handle errors gracefully

**Dashboard Rules**:
- Limit result sets
- Use paging for large data
- Cache when appropriate

### 4. Security

**DO**:
- Use OneStream security model
- Validate user permissions
- Encrypt sensitive data
- Use secure connection strings

**DON'T**:
- Hard-code passwords
- Bypass security checks
- Store credentials in code

### 5. Testing Strategy

1. **Unit Testing**: Test individual rules
2. **Integration Testing**: Test rule interactions
3. **Performance Testing**: Check with production data volumes
4. **User Acceptance**: Validate business logic

## Common Patterns

### 1. Master-Detail Processing
```vb
' Finance Rule calling sub-routines
Dim entities = api.Entity.GetDescendants()
For Each entity In entities
    api.Data.Calculate("F#CalculateMetrics", entity)
Next
```

### 2. Error Handling
```vb
Try
    ' Business logic
    PerformCalculation()
Catch ex As Exception
    api.LogError($"Calculation failed: {ex.Message}")
    Throw
End Try
```

### 3. Parameter Usage
```vb
' Dashboard rule with parameters
Dim year = api.Parameters.GetParameter("Year")
Dim scenario = api.Parameters.GetParameter("Scenario")
Dim sql = $"SELECT * FROM Data WHERE Year={year} AND Scenario='{scenario}'"
```

### 4. Conditional Logic
```vb
' Transformation conditional rule
If sourceValue = "CORP" Then
    If accountType = "Revenue" Then
        Return "E#Corporate:UD1#External"
    Else
        Return "E#Corporate:UD1#Internal"
    End If
End If
```

## Troubleshooting Guide

### Common Issues

1. **Import Fails**
   - Check XML syntax
   - Verify all dependencies exist
   - Review compilation errors
   - Check user permissions

2. **Rule Doesn't Execute**
   - Verify rule is attached to correct object
   - Check execution triggers
   - Review error logs
   - Test with debug logging

3. **Performance Problems**
   - Profile database queries
   - Check data volumes
   - Review calculation logic
   - Consider caching

4. **Unexpected Results**
   - Add debug logging
   - Test with simple data
   - Verify dimension mappings
   - Check calculation order

## Summary

Understanding these components is crucial for effective OneStream development:

1. **Each rule type has a specific purpose** - Use the right tool for the job
2. **Rules interact in predictable ways** - Understand the flow
3. **XML packages are deployment units** - They contain your code
4. **Testing is critical** - Rules execute in production
5. **Version control is essential** - Track all changes

The extension helps manage these components locally, but understanding what happens when they're deployed to OneStream is key to successful implementations.

---

**Related Documentation**:
- [Free Features](Free-Features) - How to work with components locally
- [Premium Features](Premium-Features) - Advanced component management
- [OneStream Setup](OneStream-Setup) - Platform configuration
- [Configuration Guide](Configuration-Guide) - Extension settings for components

*This guide covers the standard OneStream components. Specific implementations may have custom patterns or additional considerations.*