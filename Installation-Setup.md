# Installation & Setup Guide

This guide will walk you through installing and setting up the OneStream Code Utility extension for VS Code or Cursor IDE.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Installation Methods](#installation-methods)
- [Initial Setup](#initial-setup)
- [Quick Start](#quick-start)
- [Project Structure Setup](#project-structure-setup)
- [Connection Configuration (Premium)](#connection-configuration-premium)
- [Verification](#verification)
- [Next Steps](#next-steps)

## Prerequisites

### System Requirements
- **IDE**: VS Code 1.60.0+ or Cursor IDE (any version)
- **OneStream**: Version 7.0 or higher
- **Operating System**: Windows 10+, macOS 10.14+, or Linux (Ubuntu 18.04+)
- **Memory**: Minimum 4GB RAM (8GB recommended)
- **Storage**: 500MB free space
- **Network**: HTTPS access to OneStream environment

### Optional Requirements
- **Git**: Recommended for version control
- **Node.js**: For advanced customization (not required for basic use)
- **.NET Framework**: For C# business rules (Windows)

## Installation Methods

### Method 1: VS Code Marketplace (Recommended)

1. **Open VS Code**
   ```
   Windows: Win + S → "VS Code"
   macOS: Cmd + Space → "Visual Studio Code"
   Linux: Search → "VS Code"
   ```

2. **Open Extensions Panel**
   - Click Extensions icon in Activity Bar (left sidebar)
   - Or press: `Ctrl+Shift+X` (Windows/Linux) or `Cmd+Shift+X` (macOS)

3. **Search and Install**
   - Type: "OneStream Code Utility"
   - Click the blue "Install" button
   - Wait for installation to complete

4. **Reload VS Code**
   - Click "Reload" when prompted
   - Or restart VS Code manually

### Method 2: Cursor IDE Installation

1. **Open Cursor IDE**
   ```
   Windows: Win + S → "Cursor"
   macOS: Cmd + Space → "Cursor"
   Linux: Search → "Cursor"
   ```

2. **Access Extensions**
   - Click Extensions icon in Activity Bar
   - Or press: `⇧⌘X` (macOS) or `Ctrl+Shift+X` (Windows/Linux)

3. **Install Extension**
   - Search: "OneStream Code Utility"
   - Click "Install"
   - Extension will be automatically configured

### Method 3: Manual Installation (VSIX File)

Use this method for:
- Offline installations
- Specific version requirements
- Corporate environments with marketplace restrictions

1. **Download VSIX File**
   - Visit [Releases Page](https://github.com/onpointepm/onestream-code-utility/releases)
   - Download latest `.vsix` file

2. **Install via Command Palette**
   - Open Command Palette: `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS)
   - Type: "Extensions: Install from VSIX..."
   - Select downloaded `.vsix` file
   - Click "Install"

3. **Alternative: Command Line Installation**
   ```bash
   # VS Code
   code --install-extension onestream-code-utility-5.0.0.vsix
   
   # Cursor
   cursor --install-extension onestream-code-utility-5.0.0.vsix
   ```


## Initial Setup

### Step 1: Create Your First Project

1. **Create Project Directory**
   ```bash
   mkdir my-onestream-project
   cd my-onestream-project
   ```

2. **Open in IDE**
   ```bash
   # VS Code
   code .
   
   # Cursor
   cursor .
   ```

### Step 2: Initialize OneStream Structure

1. **Open Command Palette**
   - Press: `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS)

2. **Run Setup Command**
   - Type: "OneStream: Setup Folder Structure"
   - Press Enter

3. **Created Structure**
   ```
   my-onestream-project/
   ├── .onestream-metadata/
   │   └── metadata.json
   ├── Assemblies/
   ├── Connector/
   ├── ConditionalRule/
   ├── CubeViewExtender/
   ├── DashboardDataSet/
   ├── DashboardExtender/
   ├── DataQualityEventHandler/
   ├── Extender/
   ├── Finance/
   ├── Parser/
   ├── SmartIntegrationFunction/
   ├── Spreadsheet/
   ├── TransformationEventHandler/
   ├── TransformationRule/
   ├── .gitignore
   └── README.md
   ```

### Step 3: Configure Git (Recommended)

1. **Initialize Git Repository**
   ```bash
   git init
   ```

2. **Configure Git User**
   ```bash
   git config user.name "Your Name"
   git config user.email "your.email@company.com"
   ```

3. **Initial Commit**
   ```bash
   git add .
   git commit -m "Initial OneStream project setup"
   ```

## Quick Start

### Import Your First OneStream File

1. **Export from OneStream**
   - In OneStream, navigate to Application → Tools → Load/Extract
   - Select business rules to export
   - Choose "Export to File" → XML format
   - Save to your computer

2. **Import into Project**
   - Open Command Palette: `Ctrl+Shift+P`
   - Run: "OneStream: Import OneStream Files (XML/ZIP)"
   - Select your exported XML file
   - Files are automatically organized

3. **View Imported Rules**
   - Click OneStream icon in Activity Bar (left sidebar)
   - Browse organized rules in tree view
   - Double-click to open and edit

### Edit and Export Back to OneStream

1. **Make Changes**
   - Open any imported rule file
   - Edit the code as needed
   - Save changes: `Ctrl+S`

2. **Generate XML for OneStream**
   - Select files in OneStream Explorer
   - Right-click → "Generate XML"
   - Choose output location
   - Import generated XML back to OneStream

## Project Structure Setup

### Standard Folder Organization

The extension creates a standard folder structure matching OneStream's organization:

```
Project Root/
│
├── Business Rules/
│   ├── Extender/               # Extender rules
│   ├── Finance/                # Finance rules
│   ├── Connector/              # Data connectors
│   ├── Parser/                 # Data parsers
│   ├── ConditionalRule/        # Conditional logic
│   └── TransformationRule/     # SQL transformations
│
├── Dashboard Components/
│   ├── DashboardExtender/      # Dashboard extenders
│   ├── DashboardDataSet/       # Dashboard datasets
│   └── CubeViewExtender/       # Cube view extenders
│
├── Integration/
│   ├── SmartIntegrationFunction/  # SI functions
│   ├── TransformationEventHandler/ # Event handlers
│   └── DataQualityEventHandler/   # DQ handlers
│
├── Assemblies/                 # Custom assemblies
│   └── [Workspace]/
│       └── [MaintenanceUnit]/
│           └── [Assembly]/
│
├── Spreadsheet/                # Spreadsheet rules
│
└── .onestream-metadata/        # Metadata storage
    ├── metadata.json
    └── connections.json
```

### Custom Folder Configuration

Add custom folders for your organization:

1. **Open Settings**
   - File → Preferences → Settings
   - Search: "onestream.customFolders"

2. **Add Custom Folders**
   ```json
   {
     "onestream.customFolders": [
       "CustomReports",
       "Utilities",
       "Testing"
     ]
   }
   ```

3. **Folders Created Automatically**
   - Run: "OneStream: Setup Folder Structure"
   - Custom folders added to project

## Connection Configuration (Premium)

### Prerequisites

Before configuring connections in VS Code, you must complete the OneStream setup:

1. **OneStream Package Import** - Required for REST API access
2. **REST API Configuration** - Must be enabled in OneStream
3. **Bearer Token** - Obtained from OneStream

📘 **See [OneStream Setup Guide](OneStream-Setup)** for detailed instructions on:
- Importing the OneStream package
- Enabling REST API access
- Obtaining bearer tokens
- Configuring permissions

### Add OneStream Connection

1. **Open Connection Panel**
   - Click OneStream icon in Activity Bar
   - Find "Connections" section
   - Click "+" button

2. **Enter Connection Details**
   
   | Field | Description | Example |
   |-------|-------------|---------|
   | Name | Friendly connection name | "Production" |
   | Base URL | OneStream server URL | "https://onestream.company.com" |
   | Application | OneStream application name | "MainApplication" |
   | Bearer Token | Authentication token | "eyJhbGc..." |
   | Environment | Environment type | "prod" |

3. **Obtain Bearer Token**
   - Follow the detailed steps in [OneStream Setup → Obtaining a Bearer Token](OneStream-Setup#obtaining-a-bearer-token)
   - Quick method: Browser Developer Tools → Network tab → Authorization header
   - Copy the token value (without "Bearer " prefix)

4. **Test Connection**
   - Click "Test" button
   - Verify connection successful
   - Save configuration

### Multiple Connections

Manage multiple environments:

1. **Add Connections**
   ```
   Development → dev.onestream.company.com
   Testing → test.onestream.company.com
   Production → prod.onestream.company.com
   ```

2. **Switch Active Connection**
   - Click connection name in status bar
   - Select from dropdown
   - Active connection marked with checkmark

3. **Connection Indicators**
   - 🟢 Development (safe)
   - 🟡 Testing (caution)
   - 🔴 Production (careful!)

## Verification

### Verify Installation

1. **Check Extension**
   - Open Extensions panel
   - Search: "OneStream"
   - Should show "Installed" badge

2. **Check Commands**
   - Open Command Palette
   - Type: "OneStream"
   - Should see list of commands

3. **Check Activity Bar**
   - Look for OneStream icon in left sidebar
   - Click to open OneStream Explorer

### Test Basic Functionality

1. **Test Import**
   ```xml
   <!-- Save as test.xml -->
   <?xml version="1.0" encoding="utf-8"?>
   <OneStreamXF>
     <extensibilityRules>
       <rule>
         <name>TestRule</name>
         <type>Extender</type>
         <sourceCode>
           'Test Rule Code
           Imports System
         </sourceCode>
       </rule>
     </extensibilityRules>
   </OneStreamXF>
   ```

2. **Import Test File**
   - Run: "OneStream: Import OneStream Files"
   - Select test.xml
   - Verify file created in /Extender/TestRule.vb

### Troubleshooting Installation

#### Extension Not Visible
- Restart VS Code/Cursor
- Check extension is enabled
- Verify minimum version requirements

#### Commands Not Working
- Check Output panel for errors
- View → Output → Select "OneStream Code Utility"
- Report issues with error messages

#### OneStream Icon Missing
- Right-click Activity Bar
- Ensure "OneStream" is checked
- Restart IDE if needed

## Next Steps

### For Free Users

1. **Import Existing Rules**
   - [Import OneStream Files](Free-Features#import-onestream-files)
   - [Organize with Metadata](Free-Features#metadata-management)

2. **Setup Version Control**
   - [Git Integration Guide](Git-Integration)
   - [Team Collaboration](Git-Integration#team-workflows)

3. **Learn Core Features**
   - [File Organization](Free-Features#file-organization--management)
   - [XML Generation](Free-Features#export-to-onestream-xml)

### For Premium Users

1. **Activate License**
   - [Start Free Trial](Commands-Reference#start-free-trial)
   - [Enter License Key](Commands-Reference#activate-license)

2. **Configure Connections**
   - [Connection Management](Premium-Features#connection-management)
   - [Security Best Practices](Premium-Features#security)

3. **Explore Premium Features**
   - [SQL Query Editor](SQL-Query-Editor)
   - [Error Log Viewer](Error-Log-Viewer)
   - [Rule Synchronization](Rule-Synchronization)

### Learning Resources

- **Video Tutorials**
  - [Installation Walkthrough (5 min)](https://youtube.com/...)
  - [First Project Setup (10 min)](https://youtube.com/...)

- **Sample Projects**
  - Use the built-in project setup commands
  - Create templates from existing rules

- **Documentation**
  - [Complete Feature Guide](Free-Features)
  - [Command Reference](Commands-Reference)
  - [FAQ](FAQ)

---

**Need Help?** Check our [Troubleshooting Guide](Troubleshooting) or ask in [Community Support](https://github.com/onpointepm/onestream-code-utility/discussions)

**Ready to explore?** Continue to [Free Features](Free-Features) →