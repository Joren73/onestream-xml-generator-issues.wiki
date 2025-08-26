# Git Integration

Complete guide to using Git version control with OneStream business rules, including workflows, best practices, and team collaboration strategies.

## Table of Contents
- [Overview](#overview)
- [Initial Setup](#initial-setup)
- [Repository Structure](#repository-structure)
- [Gitignore Configuration](#gitignore-configuration)
- [Development Workflow](#development-workflow)
- [Branching Strategies](#branching-strategies)
- [Team Collaboration](#team-collaboration)
- [Merge Conflict Resolution](#merge-conflict-resolution)
- [CI/CD Integration](#cicd-integration)
- [Best Practices](#best-practices)

## Overview

Git integration enables:
- **Version Control**: Track all changes to business rules
- **Collaboration**: Multiple developers working simultaneously
- **History**: Complete audit trail of modifications
- **Rollback**: Revert to previous versions when needed
- **Branching**: Isolated development and testing
- **Backup**: Distributed backup of all rules

### Benefits for OneStream Development
- Track business rule evolution
- Collaborate without overwriting changes
- Review code changes before deployment
- Maintain separate development/production branches
- Automated deployment pipelines

## Initial Setup

### 1. Initialize Git Repository

```bash
# Create new project
mkdir onestream-rules
cd onestream-rules

# Initialize Git
git init

# Setup OneStream folder structure
code . # or cursor .
# Run: OneStream: Setup Folder Structure

# Initial commit
git add .
git commit -m "Initial project setup with OneStream folder structure"
```

### 2. Connect to Remote Repository

```bash
# GitHub
git remote add origin https://github.com/username/onestream-rules.git

# Azure DevOps
git remote add origin https://dev.azure.com/org/project/_git/onestream-rules

# GitLab
git remote add origin https://gitlab.com/username/onestream-rules.git

# Push initial commit
git push -u origin main
```

### 3. Configure Git Settings

```bash
# Set user information
git config user.name "Your Name"
git config user.email "your.email@company.com"

# OneStream-specific settings
git config core.autocrlf true  # Windows
git config core.autocrlf input # Mac/Linux

# Large file handling (for assemblies)
git lfs track "*.dll"
git lfs track "*.exe"
```

### 4. Generate Personal Access Token (PAT)

For secure authentication with remote repositories, you'll need a Personal Access Token instead of a password.

**Video Tutorial**: [Generate a PAT](https://youtu.be/G5n4tLJki38)

#### GitHub PAT Setup
1. Go to GitHub Settings → Developer settings → Personal access tokens
2. Click "Generate new token (classic)"
3. Select scopes: `repo`, `workflow` (if using Actions)
4. Copy token immediately (won't be shown again)
5. Use token as password when prompted:
```bash
git push origin main
Username: your-github-username
Password: [paste-your-PAT-here]
```

#### Azure DevOps PAT Setup
1. Go to User Settings → Personal Access Tokens
2. Click "New Token"
3. Select scope: Code (Read & Write)
4. Copy and save token securely

#### Store PAT Securely
```bash
# Use credential helper to cache token
git config --global credential.helper cache

# Or store permanently (less secure)
git config --global credential.helper store

# For macOS, use keychain
git config --global credential.helper osxkeychain
```

## Repository Structure

### Recommended Structure

```
onestream-rules/
├── .git/                    # Git repository
├── .gitignore              # Git ignore patterns
├── .onestream-metadata/    # Metadata (partially ignored)
├── .vscode/                # VS Code settings
├── README.md               # Project documentation
├── CHANGELOG.md            # Version history
├── /Assemblies/            # Assembly projects
├── /Connector/             # Data connectors
├── /Extender/              # Extensibility rules
├── /Finance/               # Finance rules
├── /Parser/                # Parser rules
├── /DashboardExtender/     # Dashboard extenders
├── /DashboardDataSet/      # Dashboard datasets
├── /SmartIntegrationFunction/ # SI functions
├── /TransformationRule/    # Transformation rules
├── /Documentation/         # Additional docs
├── /Scripts/               # Utility scripts
└── /Tests/                 # Test files
```

### File Organization

```
/Finance/
├── FinanceCalc_Main.vb       # Main calculation
├── FinanceCalc_Helpers.vb    # Helper functions
├── FinanceCalc_Tests.vb      # Unit tests
└── README.md                  # Rule documentation
```

## Gitignore Configuration

### OneStream-Specific .gitignore

```gitignore
# OneStream specific
.onestream-metadata/connections.json  # Contains sensitive tokens
.onestream-selections.json            # User-specific selections
GeneratedXML/                         # Generated files
*.tmp                                # Temporary files
*.bak                                # Backup files
onestream-token-*                    # Token files

# VS Code / Cursor
.vscode/*
!.vscode/settings.json
!.vscode/tasks.json
!.vscode/launch.json
!.vscode/extensions.json
*.code-workspace

# OS Files
.DS_Store
Thumbs.db
desktop.ini

# Build outputs
*.dll
*.exe
!Dependencies/*.dll               # Except required assemblies

# Logs
*.log
logs/
*.audit

# Test results
TestResults/
coverage/
*.trx

# Backup files
backup/
*.backup
*.old

# User-specific
*.user
*.suo
*.sln.docstates
```

### Update Gitignore Command

```
Command Palette → OneStream: Update .gitignore
```

Automatically adds OneStream patterns to existing .gitignore.

## Development Workflow

### 1. Feature Development

```bash
# 1. Create feature branch
git checkout -b feature/new-calculation

# 2. Pull latest rules from OneStream
# Run: OneStream: Pull All Unencrypted Rules

# 3. Make changes to rules
# Edit files in VS Code/Cursor

# 4. Test locally
# Generate XML and test in dev environment

# 5. Commit changes
git add .
git commit -m "Add new variance calculation to Finance rules"

# 6. Push to remote
git push origin feature/new-calculation

# 7. Create pull request
# Review and merge via GitHub/GitLab/Azure DevOps
```

### 2. Daily Workflow

```bash
# Morning sync
git pull origin main
# Run: OneStream: Check Sync Status
# Run: OneStream: Pull All Unencrypted Rules

# Work on features
git checkout -b feature/daily-work
# Make changes...

# End of day
git add .
git commit -m "Daily progress: Updated calculations"
git push origin feature/daily-work

# Create draft PR for tomorrow
```

### 3. Release Workflow

```bash
# 1. Create release branch
git checkout -b release/v1.0.0

# 2. Final testing
# Generate XML
# Test in UAT environment

# 3. Tag release
git tag -a v1.0.0 -m "Release version 1.0.0"

# 4. Merge to main
git checkout main
git merge release/v1.0.0

# 5. Push with tags
git push origin main --tags

# 6. Deploy to production
# Import XML to production OneStream
```

## Branching Strategies

### 1. Git Flow

```
main (production)
  ├── develop (integration)
  │   ├── feature/calc-update
  │   ├── feature/new-connector
  │   └── feature/dashboard
  ├── release/v1.0.0
  └── hotfix/critical-fix
```

**Workflow**:
1. Feature branches from develop
2. Merge features to develop
3. Create release from develop
4. Merge release to main and develop
5. Hotfixes from main, merge back to main and develop

### 2. GitHub Flow (Simplified)

```
main
  ├── feature/update-1
  ├── feature/update-2
  └── fix/bug-123
```

**Workflow**:
1. Create branch from main
2. Make changes
3. Create pull request
4. Review and merge to main
5. Deploy from main

### 3. Environment Branches

```
production
  ├── uat
  │   └── development
  │       ├── feature/new-rule
  │       └── fix/calculation
```

**Workflow**:
1. Develop in feature branches
2. Merge to development for testing
3. Promote to UAT for user testing
4. Merge to production for release

## Team Collaboration

### 1. Pull Request Template

Create `.github/pull_request_template.md`:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Rules Modified
- [ ] Extender: 
- [ ] Finance: 
- [ ] Connector: 
- [ ] Other: 

## Testing
- [ ] Tested in development environment
- [ ] Unit tests pass
- [ ] No errors in OneStream error log

## Checklist
- [ ] Code follows OneStream best practices
- [ ] Comments explain complex logic
- [ ] Documentation updated
- [ ] No hardcoded values
- [ ] Metadata updated

## Screenshots (if applicable)
```

### 2. Code Review Process

```yaml
# .github/CODEOWNERS
# Global owners
* @teamlead @senior-dev

# Specific folders
/Finance/ @finance-team
/Connector/ @integration-team
/DashboardExtender/ @ui-team
```

### 3. Commit Message Convention

```
type(scope): description

[optional body]

[optional footer]
```

**Examples**:
```bash
feat(finance): add variance calculation
fix(connector): handle null values in import
docs(readme): update setup instructions
refactor(extender): optimize performance
test(finance): add unit tests for calculations
```

## Merge Conflict Resolution

### 1. Common Conflict Scenarios

#### Scenario: Both modified same rule

```vb
<<<<<<< HEAD
Dim variance = actual - budget
=======
Dim variance = (actual - budget) / budget * 100
>>>>>>> feature/percentage-calc
```

**Resolution**:
```vb
' Combine both changes
Dim variance = actual - budget
Dim variancePercent = variance / budget * 100
```

### 2. Resolution Strategy

```bash
# 1. Pull latest changes
git pull origin main

# 2. Merge or rebase
git merge main
# or
git rebase main

# 3. Resolve conflicts in VS Code
# Use VS Code merge conflict resolver

# 4. Test merged code
# Generate XML and test

# 5. Commit resolution
git add .
git commit -m "Merge main, resolve calculation conflict"

# 6. Push changes
git push origin feature/your-branch
```

### 3. Preventing Conflicts

- **Communication**: Coordinate who works on which rules
- **Small PRs**: Merge frequently with small changes
- **Rule Ownership**: Assign primary maintainers
- **Lock Files**: Use when making major changes

## CI/CD Integration

### 1. GitHub Actions

`.github/workflows/onestream-ci.yml`:

```yaml
name: OneStream CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  validate:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '16'
    
    - name: Validate XML Structure
      run: |
        npm install -g xmllint
        find . -name "*.xml" -exec xmllint --noout {} \;
    
    - name: Check Rule Syntax
      run: |
        # Custom script to validate VB.NET syntax
        ./scripts/validate-rules.sh
    
    - name: Run Tests
      run: |
        # Run unit tests if available
        ./scripts/run-tests.sh
    
    - name: Generate XML
      run: |
        # Use OneStream CLI or API
        ./scripts/generate-xml.sh
    
    - name: Upload Artifacts
      uses: actions/upload-artifact@v2
      with:
        name: generated-xml
        path: GeneratedXML/
```

### 2. Azure Pipelines

`azure-pipelines.yml`:

```yaml
trigger:
  branches:
    include:
    - main
    - develop

pool:
  vmImage: 'windows-latest'

steps:
- task: PowerShell@2
  displayName: 'Validate Rules'
  inputs:
    targetType: 'inline'
    script: |
      # Validate OneStream rules
      .\scripts\Validate-Rules.ps1

- task: PowerShell@2
  displayName: 'Generate XML'
  inputs:
    targetType: 'inline'
    script: |
      # Generate OneStream XML
      .\scripts\Generate-XML.ps1

- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: 'GeneratedXML'
    ArtifactName: 'OneStreamXML'
```

### 3. Automated Deployment

```yaml
# Deploy to OneStream (example)
deploy:
  stage: deploy
  script:
    - curl -X POST https://onestream.company.com/api/import \
        -H "Authorization: Bearer $ONESTREAM_TOKEN" \
        -F "file=@GeneratedXML/rules.xml"
  only:
    - main
```

## Best Practices

### 1. Commit Practices

**Do**:
- Commit frequently with clear messages
- Group related changes
- Test before committing
- Include rule name in commit message

**Don't**:
- Commit broken code
- Mix unrelated changes
- Commit sensitive data (tokens, passwords)
- Use generic messages like "updates"

### 2. Branch Management

```bash
# Clean up old branches
git branch -d feature/completed-feature
git push origin --delete feature/completed-feature

# Keep branches up to date
git checkout feature/my-feature
git rebase main

# Use descriptive names
feature/finance-variance-calc  ✅
feature/update                 ❌
```

### 3. Documentation

Always update documentation:
- README.md for rule changes
- CHANGELOG.md for versions
- Inline comments for complex logic
- Wiki for process documentation

### 4. Security

```bash
# Never commit tokens
echo "Bearer abc123..." ❌

# Use environment variables
echo $ONESTREAM_TOKEN ✅

# Scan for secrets
git secrets --scan
```

### 5. Backup Strategy

```bash
# Regular backups
git bundle create backup.bundle --all

# Mirror to backup repository
git push backup --mirror

# Archive releases
git archive --format=zip --output=release-v1.0.0.zip v1.0.0
```

## Troubleshooting

### Common Issues

#### Large File Issues
```bash
# Use Git LFS for large files
git lfs track "*.dll"
git add .gitattributes
git commit -m "Track DLLs with LFS"
```

#### Line Ending Issues
```bash
# Configure line endings
git config core.autocrlf true  # Windows
git config core.autocrlf input # Mac/Linux

# Fix existing files
git add --renormalize .
git commit -m "Normalize line endings"
```

#### Permission Issues
```bash
# Fix file permissions
git update-index --chmod=+x script.sh
```

#### History Cleanup
```bash
# Remove sensitive data from history
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch path/to/sensitive-file" \
  --prune-empty --tag-name-filter cat -- --all
```

---

**Related Documentation**
- [Installation & Setup](Installation-Setup) - Initial Git setup
- [Team Collaboration](Premium-Features) - Collaboration features
- [Configuration Guide](Configuration-Guide) - Git configuration