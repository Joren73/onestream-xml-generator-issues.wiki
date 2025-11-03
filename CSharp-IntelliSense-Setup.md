# OneStream C# IntelliSense Setup Guide

Enable full IntelliSense (autocomplete, parameter hints, type information) for OneStream business rules written in C#, including support for `BRApi`, `SessionInfo`, `DashboardExtenderArgs`, and all other OneStream types.

## Table of Contents
- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Getting OneStream DLLs](#getting-onestream-dlls)
- [Setup Steps](#setup-steps)
- [Testing IntelliSense](#testing-intellisense)
- [Troubleshooting](#troubleshooting)

## Overview

This feature enables full C# IntelliSense support in VS Code for OneStream business rule development. Once configured, you'll get:

- ✅ Full IntelliSense for all OneStream APIs
- ✅ Parameter hints and documentation
- ✅ Type checking and error detection
- ✅ Faster development with autocomplete
- ✅ Reduces need to reference documentation

## Prerequisites

Before setting up IntelliSense, ensure you have:

1. **OneStream DLLs** - Download from OneStream Self-Hosted Server installer (see instructions below)
2. **C# Extension** - Microsoft C# extension (`ms-dotnettools.csharp`) installed in VS Code
3. **.NET Framework 4.8** - Required for OneStream compatibility

### Installing C# Extension

```
1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X / Cmd+Shift+X)
3. Search for "C#"
4. Install "C# for Visual Studio Code" by Microsoft
```

## Getting OneStream DLLs

To use IntelliSense, you need the OneStream DLL files. These are obtained by downloading the OneStream Self-Hosted Server installer:

### Download & Installation Process

1. **Download the Self-Hosted Server installer** for your OneStream version (e.g., v8.x, v9.x)
2. **Install ONLY the App Server** component - you don't need to configure anything
3. **Locate the DLL files** after installation:
   - **Windows**: `C:\Program Files\OneStream Software\OneStreamAppRoot\OneStreamApp\`
   - Or copy the DLLs to a convenient location for easier access
4. **Note the path** - you'll need to provide this when setting up IntelliSense

> **Important**: You only need to install the files, not configure or run the server. The extension just needs access to the DLL files for IntelliSense support.

### Required OneStream DLLs

The following DLLs are essential for full IntelliSense support:

#### Core DLLs (Minimum Required)
- `OneStream.SharedCommonBase.dll`
- `OneStream.SharedCommonBusinessRules.dll`
- `OneStream.FinanceEngine.dll`
- `OneStream.SharedEngineBase.dll`
- `OneStreamWcfService.dll`

#### Additional DLLs for Full Support
- `OneStream.FinanceDatabaseTables.dll`
- `OneStream.FinanceEngineMetadata.dll`
- `OneStream.SharedWcfContract.dll`
- `OneStream.SharedCoreWcf.dll`
- `OneStream.SharedEngine.dll`
- `OneStream.SharedDatabaseTables.dll`
- `OneStream.StageDatabaseTables.dll`
- `OneStream.StageEngine.dll`
- `OneStream.SharedCommonNetStd.dll`

## Setup Steps

### Step 1: Configure Extension Settings

Open VS Code settings and configure the OneStream IntelliSense DLL path:

1. Open Settings (Ctrl+, / Cmd+,)
2. Search for "onestream intellisense"
3. Set the following options:

```json
{
  "onestream.intellisense.enabled": true,
  "onestream.intellisense.dllPath": "C:\\Program Files\\OneStream Software\\OneStreamAppRoot\\OneStreamApp\\",
  "onestream.intellisense.autoSetup": true
}
```

> **Note**: Use the actual path where your OneStream DLLs are located. Use double backslashes (`\\`) on Windows.

### Step 2: Use Extension Command

Run the setup command from the command palette:

```
Command: OneStream: Setup C# IntelliSense
Shortcut: Ctrl+Shift+P (Cmd+Shift+P on Mac)
```

The extension will:
1. Prompt for DLL path (if not already configured)
2. Create necessary configuration files
3. Set up project references
4. Restart OmniSharp language server

### Step 3: Verify Configuration Files

The extension creates the following files in your workspace:

#### `Directory.Build.props`
```xml
<Project>
  <PropertyGroup>
    <OneStreamLibPath>C:\Program Files\OneStream Software\OneStreamAppRoot\OneStreamApp\</OneStreamLibPath>
  </PropertyGroup>
</Project>
```

#### `OneStreamBusinessRules.csproj`
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net48</TargetFramework>
    <LangVersion>latest</LangVersion>
    <PlatformTarget>AnyCPU</PlatformTarget>
    <OutputType>Library</OutputType>
    <RootNamespace>OneStreamBusinessRules</RootNamespace>
    <AssemblyName>OneStreamBusinessRules</AssemblyName>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <NoWarn>1701;1702;1591</NoWarn>
    <EnableDefaultCompileItems>false</EnableDefaultCompileItems>
  </PropertyGroup>

  <ItemGroup>
    <!-- Core OneStream DLL References -->
    <Reference Include="OneStream.SharedCommonBase">
      <HintPath>$(OneStreamLibPath)\OneStream.SharedCommonBase.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStream.SharedCommonBusinessRules">
      <HintPath>$(OneStreamLibPath)\OneStream.SharedCommonBusinessRules.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStream.SharedWcfContract">
      <HintPath>$(OneStreamLibPath)\OneStream.SharedWcfContract.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStream.SharedCoreWcf">
      <HintPath>$(OneStreamLibPath)\OneStream.SharedCoreWcf.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStream.FinanceEngine">
      <HintPath>$(OneStreamLibPath)\OneStream.FinanceEngine.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStream.FinanceDatabaseTables">
      <HintPath>$(OneStreamLibPath)\OneStream.FinanceDatabaseTables.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStream.SharedCommonNetStd">
      <HintPath>$(OneStreamLibPath)\OneStream.SharedCommonNetStd.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStream.FinanceEngineMetadata">
      <HintPath>$(OneStreamLibPath)\OneStream.FinanceEngineMetadata.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStream.SharedEngine">
      <HintPath>$(OneStreamLibPath)\OneStream.SharedEngine.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStream.SharedDatabaseTables">
      <HintPath>$(OneStreamLibPath)\OneStream.SharedDatabaseTables.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStream.StageDatabaseTables">
      <HintPath>$(OneStreamLibPath)\OneStream.StageDatabaseTables.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStream.StageEngine">
      <HintPath>$(OneStreamLibPath)\OneStream.StageEngine.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStream.SharedEngineBase">
      <HintPath>$(OneStreamLibPath)\OneStream.SharedEngineBase.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="OneStreamWcfService">
      <HintPath>$(OneStreamLibPath)\OneStreamWcfService.dll</HintPath>
      <Private>False</Private>
    </Reference>

    <!-- System References -->
    <Reference Include="System" />
    <Reference Include="System.Core" />
    <Reference Include="System.Data" />
    <Reference Include="System.Data.DataSetExtensions" />
    <Reference Include="System.Net.Http" />
    <Reference Include="System.Xml" />
    <Reference Include="System.Xml.Linq" />
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.CSharp" Version="4.7.0" />
    <PackageReference Include="System.Data.DataSetExtensions" Version="4.5.0" />
  </ItemGroup>

  <!-- Include all C# business rule files -->
  <ItemGroup>
    <Compile Include="Finance\**\*.cs" />
    <Compile Include="Extender\**\*.cs" />
    <Compile Include="Connector\**\*.cs" />
    <Compile Include="Parser\**\*.cs" />
    <Compile Include="ConditionalRule\**\*.cs" />
    <Compile Include="DashboardDataSet\**\*.cs" />
    <Compile Include="DashboardExtender\**\*.cs" />
    <Compile Include="DashboardStringFunction\**\*.cs" />
    <Compile Include="TransformationRule\**\*.cs" />
    <Compile Include="DataManagementEventHandler\**\*.cs" />
    <Compile Include="CubeViewExtender\**\*.cs" />
    <Compile Include="SmartIntegrationFunction\**\*.cs" />
    <Compile Include="DataQualityEventHandler\**\*.cs" />
    <Compile Include="TransformationEventHandler\**\*.cs" />
    <Compile Include="WcfEventHandler\**\*.cs" />
    <Compile Include="FormsEventHandler\**\*.cs" />
  </ItemGroup>

</Project>
```

#### `omnisharp.json`
```json
{
  "FormattingOptions": {
    "EnableEditorConfigSupport": true,
    "OrganizeImports": true
  },
  "RoslynExtensionsOptions": {
    "EnableAnalyzersSupport": true,
    "EnableDecompilationSupport": true,
    "EnableImportCompletion": true,
    "EnableAsyncCompletion": true
  },
  "FileOptions": {
    "SystemExcludeSearchPatterns": [
      "**/node_modules/**/*",
      "**/bin/**/*",
      "**/obj/**/*",
      "**/.git/**/*"
    ]
  },
  "MsBuild": {
    "UseLegacySdkResolver": false,
    "EnablePackageAutoRestore": true,
    "LoadProjectsOnDemand": false,
    "UseBundledOnly": false
  }
}
```

#### `.vscode/settings.json` additions
```json
{
  "editor.quickSuggestions": {
    "other": true,
    "comments": false,
    "strings": true
  },
  "editor.suggestOnTriggerCharacters": true,
  "editor.wordBasedSuggestions": "matchingDocuments",
  "editor.snippetSuggestions": "top",
  "editor.parameterHints.enabled": true,
  "editor.suggest.snippetsPreventQuickSuggestions": false,
  "editor.tabCompletion": "on",
  "editor.acceptSuggestionOnEnter": "on",

  "omnisharp.useGlobalMono": "never",
  "omnisharp.enableRoslynAnalyzers": true,
  "omnisharp.enableEditorConfigSupport": true,
  "omnisharp.enableAsyncCompletion": true,
  "omnisharp.enableDecompilationSupport": true,
  "omnisharp.useModernNet": false,
  "omnisharp.path": "latest",
  "omnisharp.projectLoadTimeout": 120,
  "omnisharp.msbuild.useBundledOnly": false,
  "omnisharp.msbuild.enabled": true,

  "dotnet.server.useOmnisharp": true,
  "dotnet.completion.showCompletionItemsFromUnimportedNamespaces": true,
  "dotnet.codeLens.enableReferencesCodeLens": true,

  "csharp.semanticHighlighting.enabled": true,

  "[csharp]": {
    "editor.defaultFormatter": "ms-dotnettools.csharp",
    "editor.formatOnSave": true,
    "editor.formatOnType": true
  },

  "files.associations": {
    "*.cs": "csharp",
    "*.os": "csharp",
    "*.osr": "csharp",
    "*.osrule": "csharp"
  }
}
```

## Testing IntelliSense

Create a test file to verify IntelliSense is working:

```csharp
using System;
using OneStream.Finance.Engine;
using OneStream.Shared.Common;
using OneStream.Shared.Engine;
using OneStream.Shared.Wcf;

namespace OneStreamBusinessRules.DashboardExtender
{
    public class TestIntelliSense
    {
        public object Main(SessionInfo si, BRGlobals globals, object api, DashboardExtenderArgs args)
        {
            // Type "BRApi." here and IntelliSense should show all available methods
            BRApi.ErrorLog.LogMessage(si, "IntelliSense is working!");

            // Test other APIs
            var dimPk = BRApi.Finance.Dim.GetDimPk(si, "Account");
            var dbConn = BRApi.Database.CreateApplicationDbConnInfo(si);

            // Test parameter hints - type "BRApi.Finance.Data." and see suggestions
            var dataBuffer = BRApi.Finance.Data.GetDataBuffer(si, dimPk);

            return null;
        }
    }
}
```

### Verification Checklist

- [ ] IntelliSense appears when typing `BRApi.`
- [ ] Parameter hints show for method calls
- [ ] Type information displays on hover
- [ ] Error squiggles appear for incorrect syntax
- [ ] Auto-completion works for OneStream types
- [ ] Go to definition works for OneStream classes

## Troubleshooting

### IntelliSense Not Working

**Problem**: No suggestions appear when typing `BRApi.`

**Solutions**:
1. Verify C# extension is installed and enabled
2. Check DLL path is correct in settings
3. Restart OmniSharp: `Ctrl+Shift+P` → "OmniSharp: Restart"
4. Reload VS Code window: `Ctrl+Shift+P` → "Developer: Reload Window"
5. Check OmniSharp output panel for errors: View → Output → Select "OmniSharp Log"

### Missing Types or Methods

**Problem**: Some OneStream types are not recognized

**Solutions**:
1. Ensure all required DLLs are present in the DLL directory
2. Check `.csproj` file references match DLL names exactly
3. Verify DLL versions match your OneStream version
4. Try adding missing DLL references to `.csproj` manually

### Build Errors

**Problem**: Red squiggles or build errors appear

**Solutions**:
1. Verify .NET Framework 4.8 is targeted in `.csproj`
2. Check for conflicting package versions
3. Ensure `EnableDefaultCompileItems` is set to `false`
4. Clear OmniSharp cache: Delete `.vs` and `obj` folders

### Slow Performance

**Problem**: IntelliSense is slow or unresponsive

**Solutions**:
1. Increase OmniSharp timeout in settings:
   ```json
   "omnisharp.projectLoadTimeout": 180
   ```
2. Exclude unnecessary folders from search:
   ```json
   "files.exclude": {
     "**/bin": true,
     "**/obj": true,
     "**/.vs": true
   }
   ```
3. Disable unused C# features:
   ```json
   "omnisharp.enableRoslynAnalyzers": false
   ```

### OmniSharp Won't Start

**Problem**: OmniSharp server fails to start

**Solutions**:
1. Check .NET Framework 4.8 is installed
2. Verify no other instances are running
3. Delete OmniSharp cache: `~/.omnisharp` (macOS/Linux) or `%USERPROFILE%\.omnisharp` (Windows)
4. Update OmniSharp to latest version in settings:
   ```json
   "omnisharp.path": "latest"
   ```

### DLL Path Issues (Windows)

**Problem**: DLL path not recognized on Windows

**Solutions**:
1. Use double backslashes in path:
   ```json
   "onestream.intellisense.dllPath": "C:\\Program Files\\OneStream Software\\OneStreamAppRoot\\OneStreamApp\\"
   ```
2. Or use forward slashes:
   ```json
   "onestream.intellisense.dllPath": "C:/Program Files/OneStream Software/OneStreamAppRoot/OneStreamApp/"
   ```
3. Verify path exists using File Explorer
4. Check folder permissions - ensure read access

### Manual Configuration

If the automatic setup fails, you can manually create the configuration files:

1. Create `Directory.Build.props` in workspace root with your DLL path
2. Create `OneStreamBusinessRules.csproj` in workspace root (use template above)
3. Create `omnisharp.json` in workspace root (use template above)
4. Update `.vscode/settings.json` with C# settings (merge with existing settings)
5. Restart OmniSharp: `Ctrl+Shift+P` → "OmniSharp: Restart"

---

**Need more help?** Visit [Troubleshooting](Troubleshooting) or [Report an Issue](https://github.com/Joren73/onestream-xml-generator-issues/issues)

**Related Topics**:
- [Premium Features](Premium-Features)
- [Configuration Guide](Configuration-Guide)
- [Installation & Setup](Installation-Setup)
