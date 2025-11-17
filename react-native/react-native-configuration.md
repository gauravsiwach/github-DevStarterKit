# Configuration Guide

> **Purpose**: This file contains all configuration options for the React Native Developer Ecosystem setup. Customize these settings to match your project's needs. AI assistants will read this file first to understand how to set up your project.

## 📖 About This File

This configuration file controls:
- **Project type** (new, existing, or auto-detect)
- **Setup automation** (auto, step-by-step, or manual)
- **Tool selection** (ESLint, Prettier, TypeScript, Jest, etc.)
- **VS Code extensions** to include
- **Advanced customization** options

**AI Instructions**: Read this file first before proceeding with setup. The `project_type` setting determines how the setup process will handle your project.

---

## 🎯 Project Type Configuration

**CRITICAL SETTING**: This determines how the setup process handles your project.

```yaml
# Project Type - Determines setup approach
project_type: "auto-detect"  # Options: "new" | "existing" | "auto-detect"
```

### Project Type Options

- **`"new"`**: Fresh project with no existing configuration files
  - All files will be created from scratch
  - No merging or checking for existing configs
  - Recommended for brand new projects

- **`"existing"`**: Project already has some configuration
  - AI will check for existing files and merge intelligently
  - Preserves your custom configurations
  - Only adds missing pieces
  - Recommended when you want to enhance an existing setup

- **`"auto-detect"`**: Automatically determine project state (default)
  - AI checks for existing config files (`.eslintrc*`, `.prettierrc`, etc.)
  - If found → treats as "existing" project
  - If not found → treats as "new" project
  - Recommended for most use cases

---

## ⚙️ Quick Configuration (Inline)

Set these flags to control automation behavior. AI assistants will read these and execute accordingly.

```yaml
# Setup Mode Configuration
setup_mode: "auto"                    # Options: "auto" | "step_by_step" | "manual"
auto_install_dependencies: true       # Automatically install all dependencies
auto_create_configs: true             # Automatically create all config files
auto_setup_ci: true                    # Automatically setup CI/CD workflows
auto_setup_hooks: true                 # Automatically setup Git hooks (Husky)
auto_setup_security: true              # Automatically setup security scanning
auto_setup_devcontainer: false        # Setup dev container (optional)
skip_dependabot: false                 # Skip Dependabot configuration
skip_codeql: false                     # Skip CodeQL security analysis
create_context_files: true             # Create CONTEXT_GUIDE.md and AI_USAGE_POLICY.md
create_cursor_settings: true           # Create .cursor/settings for Cursor users

# Tool & Extension Customization
enable_eslint: true                    # Enable ESLint setup
enable_prettier: true                  # Enable Prettier setup
enable_typescript: true                # Enable TypeScript (if using TS)
enable_jest: true                      # Enable Jest testing framework
enable_husky: true                     # Enable Husky Git hooks
enable_lint_staged: true               # Enable lint-staged

# VS Code Extensions (set to false to exclude)
extensions:
  eslint: true                          # dbaeumer.vscode-eslint
  prettier: true                        # esbenp.prettier-vscode
  editorconfig: true                   # editorconfig.editorconfig
  gitlens: true                        # eamodio.gitlens
  copilot: true                        # github.copilot
  snyk: true                           # snyk-security.snyk-vulnerability-scanner
  typescript: true                     # ms-vscode.vscode-typescript-next
  jest: true                           # orta.vscode-jest
  # Add custom extensions as needed

# Configuration Overrides (optional - see Advanced Configuration below)
use_custom_configs: false              # Set to true to use .react-native-ecosystem.config.yaml
```

---

## 🔧 Advanced Configuration (Optional)

For detailed customization, create `.react-native-ecosystem.config.yaml` in your project root:

```yaml
# .react-native-ecosystem.config.yaml
# This file allows fine-grained control over all aspects of the setup

# Tool Selection
tools:
  linting:
    enabled: true
    tool: "eslint"  # Options: "eslint" | "biome" | "none"
    config_file: ".eslintrc.js"  # Custom config file path
  
  formatting:
    enabled: true
    tool: "prettier"  # Options: "prettier" | "biome" | "none"
    config_file: ".prettierrc"
  
  type_checking:
    enabled: true
    tool: "typescript"  # Options: "typescript" | "flow" | "none"
    config_file: "tsconfig.json"
  
  testing:
    enabled: true
    tool: "jest"  # Options: "jest" | "vitest" | "none"
  
  git_hooks:
    enabled: true
    tool: "husky"  # Options: "husky" | "simple-git-hooks" | "none"

# VS Code Extensions Customization
vscode_extensions:
  # Core extensions (recommended)
  core:
    - id: "dbaeumer.vscode-eslint"
      enabled: true
    - id: "esbenp.prettier-vscode"
      enabled: true
    - id: "editorconfig.editorconfig"
      enabled: true
  
  # Optional extensions
  optional:
    - id: "eamodio.gitlens"
      enabled: true
    - id: "github.copilot"
      enabled: true
    - id: "snyk-security.snyk-vulnerability-scanner"
      enabled: true
    - id: "ms-vscode.vscode-typescript-next"
      enabled: true
    - id: "orta.vscode-jest"
      enabled: true
  
  # Custom extensions (add your own)
  custom:
    - id: "your-extension-id"
      enabled: true

# Configuration File Customization
config_overrides:
  eslint:
    # Custom ESLint rules (will be merged with defaults)
    rules:
      "no-console": "error"  # Override default "warn"
      "custom-rule": "warn"
    # Custom extends (will be merged)
    extends:
      - "custom-config"
  
  prettier:
    # Custom Prettier options (will be merged with defaults)
    options:
      printWidth: 120  # Override default 100
      singleQuote: false  # Override default true
  
  typescript:
    # Custom TypeScript compiler options (will be merged)
    compilerOptions:
      strict: false  # Override default true
      target: "es2020"  # Override default "esnext"
  
  vscode_settings:
    # Custom VS Code settings (will be merged)
    settings:
      "editor.tabSize": 4  # Override default 2
      "files.autoSave": "afterDelay"

# Dependency Customization
dependencies:
  # Add custom dev dependencies
  custom_dev_dependencies:
    - "custom-package@^1.0.0"
  
  # Exclude default dependencies (by name)
  exclude:
    - "some-package"

# CI/CD Customization
ci:
  enabled: true
  workflows:
    - name: "lint"
      enabled: true
    - name: "test"
      enabled: true
    - name: "typecheck"
      enabled: true
    - name: "security"
      enabled: true
  # Custom workflow steps
  custom_steps: []
```

---

## 📝 Configuration Summary

**Priority Order**: `.react-native-ecosystem.config.yaml` (if exists) → Inline config flags → Defaults

**AI Process**: 
1. Check `project_type` setting
2. Check for `.react-native-ecosystem.config.yaml` file
3. Check existing project configs (`.eslintrc*`, `package.json`, etc.)
4. Merge user preferences with defaults
5. Only add/update missing or explicitly configured items

**Avoiding Redundancy**: 
- Always read existing configs first
- Check `package.json` for dependencies
- Merge instead of overwrite
- Report changes before applying

---

## 🆕 Recommended Configurations by Project Type

### For New Projects

```yaml
project_type: "new"
setup_mode: "auto"
auto_install_dependencies: true
auto_create_configs: true
auto_setup_ci: true
auto_setup_hooks: true
auto_setup_security: true
```

### For Existing Projects

```yaml
project_type: "existing"
setup_mode: "step_by_step"  # Review each step before applying
auto_create_configs: false  # Manually review and merge configs
auto_install_dependencies: true  # Safe to add missing deps
auto_setup_hooks: false  # Check if Husky already exists
auto_setup_ci: false  # Review existing CI workflows first
auto_setup_security: true  # Usually safe to add
```

### For Auto-Detection (Default)

```yaml
project_type: "auto-detect"
setup_mode: "auto"  # Or "step_by_step" for more control
# AI will automatically determine the best approach
```

---

## 🔗 Related Files

- **[react-native-setup-instruction.md](./react-native-setup-instruction.md)** - Overview and navigation
- **[react-native-ai-instructions.md](./react-native-ai-instructions.md)** - How AI reads and uses this configuration
- **[react-native-setup-steps.md](./react-native-setup-steps.md)** - Step-by-step setup instructions

---

**Note for AI**: 
1. **First**: Check `project_type` setting in this file
2. **Second**: Check if `.react-native-ecosystem.config.yaml` exists in project root
3. **If config file exists**: Read it and use those settings (they override inline config)
4. **If config file doesn't exist**: Use inline configuration from this file
5. **Always check existing configs** before creating/updating
6. **For existing projects**: Compare existing configs with recommended configs, only add missing pieces
7. **Report conflicts**: If user config conflicts with recommended, ask user how to proceed

