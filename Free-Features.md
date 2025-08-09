# Free Features Guide

The OneStream Code Utility offers powerful free features that enable developers to manage OneStream business rules effectively. These features are available to all users without requiring a license.

## Table of Contents
- [Import OneStream Files](#import-onestream-files)
- [Export to OneStream XML](#export-to-onestream-xml)
- [File Organization & Management](#file-organization--management)
- [Metadata Management](#metadata-management)
- [Assembly Support](#assembly-support)
- [Project Setup Tools](#project-setup-tools)

## Import OneStream Files

### XML Import

Transform OneStream XML exports into editable code files organized by type.

#### How to Import XML Files

1. **Export from OneStream**
   - Navigate to: Application → Tools → Load/Extract
   - Select business rules
   - Export as XML
   
2. **Import to Project**
   ```
   Command Palette → OneStream: Import OneStream Files (XML/ZIP)
   Select XML file → Automatic organization
   ```

#### Supported XML Types

| XML File Type | Contains | Output Location |
|--------------|----------|-----------------|
| ExtensibilityRules.xml | Extenders, Event Handlers | /Extender/, /EventHandler/ |
| FinanceRules.xml | Finance Business Rules | /Finance/ |
| DataSources.xml | Connectors, Parsers | /Connector/, /Parser/ |
| ApplicationWorkspaces.xml | Dashboard Components | /DashboardExtender/, /DashboardDataSet/ |
| TransformationRules.xml | SQL Transformations | /TransformationRule/ |
| CubeViews.xml | Cube View Extenders | /CubeViewExtender/ |
| SmartIntegration.xml | SI Functions | /SmartIntegrationFunction/ |

#### Automatic Rule Detection

The extension automatically detects and organizes rules based on their type:

```vb
' Original XML structure
<rule>
  <name>MyExtenderRule</name>
  <type>Extender</type>
  <sourceCode><![CDATA[
    Imports System
    Namespace OneStream.BusinessRule.Extender.MyExtenderRule
      Public Class MainClass
        ' Rule code here
      End Class
    End Namespace
  ]]></sourceCode>
</rule>

' Organized as: /Extender/MyExtenderRule.vb
```

### ZIP Import

Import multiple XML files at once from OneStream ZIP exports.

#### Features
- **Batch Processing**: Automatically extracts and processes all XML files
- **Structure Preservation**: Maintains OneStream's organizational hierarchy
- **Encrypted Rule Protection**: Skips encrypted rules to protect intellectual property
- **Progress Tracking**: Shows import progress for large files

#### Process
1. Export ZIP from OneStream (multiple selections)
2. Run: "OneStream: Import OneStream Files (XML/ZIP)"
3. Select ZIP file
4. All XML files processed automatically

### Import from Clipboard

Quick import for single rules or small XML snippets.

#### Use Cases
- Testing code snippets
- Sharing rules between developers
- Quick prototyping

#### Steps
1. Copy XML content to clipboard
2. Run: "OneStream: Import Rules from Clipboard"
3. Rule automatically detected and saved

#### Example Clipboard Content
```xml
<?xml version="1.0" encoding="utf-8"?>
<OneStreamXF>
  <extensibilityRules>
    <rule>
      <name>QuickTest</name>
      <type>Extender</type>
      <sourceCode>
        ' Test code
        Return True
      </sourceCode>
    </rule>
  </extensibilityRules>
</OneStreamXF>
```

## Export to OneStream XML

### Generate XML from Files

Convert your edited code files back to OneStream-compatible XML format.

#### Single File Export
1. Right-click file in Explorer
2. Select "Generate XML"
3. Choose output location
4. Import XML to OneStream

#### Multi-File Export
1. Select multiple files in OneStream Explorer
2. Click "Generate XML" button
3. Automatic ZIP creation (configurable threshold)
4. Ready for OneStream import

### XML Structure Generation

The extension generates proper OneStream XML structure:

```xml
<?xml version="1.0" encoding="utf-8"?>
<OneStreamXF version="9.0.1.17403">
  <extensibilityRules>
    <rule>
      <name>RuleName</name>
      <type>Extender</type>
      <isGlobal>false</isGlobal>
      <accessGroup>Everyone</accessGroup>
      <maintenanceGroup>Administrators</maintenanceGroup>
      <businessRuleLanguageType>VisualBasic</businessRuleLanguageType>
      <containsEncryptedCode>false</containsEncryptedCode>
      <sourceCode><![CDATA[
        ' Your code here
      ]]></sourceCode>
    </rule>
  </extensibilityRules>
</OneStreamXF>
```

### Auto-ZIP Generation

Automatically packages multiple XML files for easier import.

#### Configuration
```json
{
  "onestream.autoZipThreshold": 2,  // Files before auto-ZIP
  "onestream.defaultExportPath": "./GeneratedXML"
}
```

#### Benefits
- Simplified multi-file imports
- Maintains relationships
- Reduces import steps
- Preserves metadata

### Preview Before Export

Preview generated XML before creating files:

1. Select files to export
2. Right-click → "Preview XML"
3. Review structure and content
4. Confirm or cancel generation

## File Organization & Management

### OneStream Explorer

A dedicated tree view for managing OneStream files.

#### Features
- **Custom Icons**: Visual indicators for each rule type
- **Multi-Select**: Batch operations support
- **Context Menus**: Right-click actions
- **Search**: Quick file location
- **Filtering**: Show/hide file types

#### Rule Type Icons
- 📘 Extender Rules
- 📗 Finance Rules
- 🔌 Connectors
- 📝 Parsers
- 📊 Dashboard Extenders
- 📈 Dashboard DataSets
- 🔄 Transformation Rules
- ⚙️ Smart Integration Functions

### Selection Management

Efficiently manage file selections for batch operations.

#### Selection Commands
| Command | Description | Shortcut |
|---------|-------------|----------|
| Select All in Folder | Select all files in current folder | Ctrl+A |
| Select Application | Select all files in project | Ctrl+Shift+A |
| Clear Selection | Deselect all files | Esc |
| Invert Selection | Toggle selection state | Ctrl+I |

#### Selection Counter
Status bar shows: `Selected: 5 files | Total: 127 files`

### Folder Structure

Standard OneStream organization automatically created:

```
Project/
├── Business Rules/
│   ├── Extender/           # General extensibility
│   ├── Finance/            # Finance calculations
│   ├── Connector/          # Data connections
│   └── Parser/             # Data parsing
│
├── Dashboards/
│   ├── DashboardExtender/  # Dashboard logic
│   └── DashboardDataSet/   # Dashboard data
│
├── Transformations/
│   ├── TransformationRule/ # SQL transformations
│   └── ConditionalRule/    # Conditional logic
│
└── Integration/
    └── SmartIntegrationFunction/  # SI functions
```

## Metadata Management

### Automatic Metadata Creation

Metadata automatically generated for all imported rules.

#### Metadata Structure
```json
{
  "RuleName": {
    "path": "/Extender/RuleName.vb",
    "type": "Extender",
    "businessRuleType": "Extender",
    "lastModified": "2024-01-01T00:00:00Z",
    "author": "developer@company.com",
    "description": "Business rule for data validation",
    "accessGroup": "Everyone",
    "maintenanceGroup": "Administrators",
    "isGlobal": false,
    "businessRuleLanguageType": "VisualBasic",
    "tags": ["validation", "data-quality"],
    "version": "1.0.0",
    "dependencies": ["CommonLibrary"],
    "notes": "Updated for Q1 requirements"
  }
}
```

### Metadata Editor

Visual editor for managing rule metadata.

#### Access Methods
1. Right-click file → "Edit Metadata"
2. Command: "OneStream: Edit Metadata"
3. Keyboard: `Ctrl+Shift+M`

#### Editable Fields
- **Description**: Rule purpose and functionality
- **Author**: Developer information
- **Access Group**: Security group assignment
- **Maintenance Group**: Admin group assignment
- **Is Global**: Scope indicator
- **Tags**: Categorization labels
- **Version**: Version tracking
- **Dependencies**: Required assemblies
- **Notes**: Additional comments

### Metadata Operations

#### Check Metadata
Ensure all rules have metadata:
```
Command: OneStream: Check Metadata
Result: Created metadata for 15 missing rules
```

#### Update Moved Files
Fix paths after reorganization:
```
Command: OneStream: Update Moved Files
Result: Updated 8 file paths in metadata
```

#### Generate Metadata Report
Export metadata summary:
```
Command: OneStream: Generate Metadata Report
Output: metadata-report-2024-01-01.csv
```

#### Report Contents
- Rule inventory
- Author statistics
- Type distribution
- Last modified dates
- Missing metadata alerts

## Assembly Support

### Assembly Organization

Hierarchical structure matching OneStream:

```
/Assemblies/
  /[WorkspaceName]/
    /[MaintenanceUnit]/
      /[AssemblyName]/
        ├── AssemblyInfo.json
        ├── MainFile.vb
        ├── HelperClass.vb
        └── Constants.vb
```

### Assembly Import

Import assemblies from OneStream:

1. Export assembly from OneStream
2. Run: "OneStream: Import Assembly"
3. Automatic organization
4. Preserve all settings

### Assembly Metadata

```json
{
  "assemblyName": "CustomCalculations",
  "workspace": "Corporate",
  "maintenanceUnit": "Finance",
  "compilerLanguage": "VisualBasic",
  "targetFramework": ".NETFramework,Version=v4.8",
  "referencedAssemblies": [
    "System.Data",
    "OneStream.Shared",
    "OneStream.Finance"
  ],
  "files": [
    "MainCalculations.vb",
    "UtilityFunctions.vb",
    "Constants.vb"
  ],
  "compilerOptions": {
    "optimize": true,
    "warningLevel": 4,
    "treatWarningsAsErrors": false
  }
}
```

### Assembly Export

Generate assembly XML for OneStream import:

1. Select assembly folder
2. Right-click → "Generate Assembly XML"
3. Includes all files and settings
4. Ready for OneStream import

## Project Setup Tools

### Folder Structure Setup

Initialize complete OneStream project structure.

#### Command
```
OneStream: Setup Folder Structure
```

#### Creates
- All standard OneStream folders
- README.md with descriptions
- .gitignore with patterns
- .onestream-metadata folder
- Sample rules (optional)

### Gitignore Management

Automatic suggestions for version control.

#### Default .gitignore
```gitignore
# OneStream Metadata
.onestream-metadata/connections.json
.onestream-metadata/*.tmp

# Generated Files
GeneratedXML/
*.generated.xml

# Temporary Files
*.tmp
*.bak
*.swp
*~

# OS Files
.DS_Store
Thumbs.db
desktop.ini

# IDE Files
.vscode/settings.json
.idea/
*.sublime-*

# Build Output
dist/
build/
out/

# Logs
*.log
logs/

# Sensitive Data
*.token
*.key
secrets.json
```

### Project Templates

Quick-start templates for common scenarios:

#### Basic Project
```
Command: OneStream: Create Basic Project
Creates: Essential folders and sample rules
```

#### Team Project
```
Command: OneStream: Create Team Project
Creates: Full structure with Git setup
```

#### Enterprise Project
```
Command: OneStream: Create Enterprise Project
Creates: Complete structure with CI/CD configs
```

### Sample Rules

Optional sample rules for learning:

```vb
' Sample Extender Rule
Namespace OneStream.BusinessRule.Extender.SampleExtender
  Public Class MainClass
    Public Function Main(ByVal si As SessionInfo, _
                        ByVal globals As BRGlobals, _
                        ByVal api As Object, _
                        ByVal args As ExtenderArgs) As Object
      Try
        Select Case args.FunctionType
          Case Is = ExtenderFunctionType.Unknown
            ' Your code here
            Return True
        End Select
        Return Nothing
      Catch ex As Exception
        Throw ErrorHandler.LogWrite(si, New XFException(si, ex))
      End Try
    End Function
  End Class
End Namespace
```

## Tips & Best Practices

### Import Best Practices
1. Always backup before importing
2. Review encrypted rule warnings
3. Use batch import for multiple files
4. Verify metadata after import

### Export Best Practices
1. Test XML in development first
2. Use preview before generating
3. Keep generated files separate
4. Version control generated XML

### Organization Best Practices
1. Follow OneStream naming conventions
2. Use consistent folder structure
3. Document custom folders
4. Regular metadata updates

### Performance Tips
1. Import smaller batches for large projects
2. Use ZIP for multiple file operations
3. Clear old generated files regularly
4. Limit selection for better performance

---

**Next Steps:**
- [Explore Premium Features](Premium-Features) for advanced capabilities
- [Learn Git Integration](Git-Integration) for team collaboration
- [View Commands Reference](Commands-Reference) for all available commands

**Need Help?** Check our [FAQ](FAQ) or visit [Community Support](https://github.com/onpointepm/onestream-code-utility/discussions)