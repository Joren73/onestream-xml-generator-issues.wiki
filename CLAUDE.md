# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the documentation wiki for the OneStream Code Utility - a VS Code/Cursor extension that enables developers to manage OneStream business rules locally with features for importing/exporting XML, file organization, version control, and direct database access.

## Key Documentation Structure

### Core Documentation Files
- **Home.md** - Main entry point and overview of the utility
- **Commands-Reference.md** - Complete reference for all available commands
- **FAQ.md** - Frequently asked questions and answers
- **Installation-Setup.md** - Installation and configuration guide
- **Troubleshooting.md** - Common issues and solutions

### Feature Documentation
- **Free-Features.md** - Documentation for free features (import/export, file organization)
- **Premium-Features.md** - Premium features overview (SQL editor, error logs, sync)
- **SQL-Query-Editor.md** - SQL Query Editor documentation

## Common Development Tasks

### Building/Testing
This is a documentation wiki repository - no build or test commands are needed. The wiki is maintained in Markdown format.

### Documentation Updates
When updating documentation:
1. Maintain consistent Markdown formatting
2. Update the _Sidebar.md if adding new pages
3. Keep cross-references between pages current
4. Follow the existing structure for new content

### Git Workflow
- Commit documentation changes with descriptive messages
- No automated tests or builds required
- Changes are immediately reflected in the wiki once pushed

## OneStream-Specific Context

### Key Concepts
- **OneStream Code Utility** - VS Code/Cursor extension for OneStream development
- **Business Rules** - VB.NET or C# code that runs in OneStream
- **XML Import/Export** - OneStream's format for transferring rules between environments
- **Rule Types** - ExtensibilityRules, FinanceRules, DataSources, DashboardComponents, etc.

### SQL Query Limitations in OneStream
- Cannot use PRINT statements in OneStream SQL
- Cannot use GO statements  
- Multiple queries must be separated into different scripts/folders
- All output must be returned via SELECT statements

### Premium vs Free Features
- **Free**: Import/Export XML, file organization, metadata management
- **Premium**: SQL Editor, Error Log Viewer, Rule Synchronization, Connection Management

## Documentation Style Guide

### Formatting Standards
- Use tables for command references and feature comparisons
- Include keyboard shortcuts for both Windows/Linux and macOS
- Provide code examples in appropriate language blocks
- Use clear headings and table of contents for navigation

### Common Sections
- Prerequisites/Requirements
- Step-by-step instructions
- Troubleshooting tips
- Related documentation links

## Important Notes

- This is documentation for an independent tool, not official OneStream software
- Supports OneStream Version 7.0 and higher
- Works with both VS Code and Cursor IDE
- Documentation should be vendor-neutral and factual