# Setup Steps - Step-by-Step Instructions

> **Purpose**: This file contains detailed step-by-step instructions for setting up a React Native development ecosystem. AI assistants should follow these steps in order, adapting based on `project_type` from `react-native-configuration.md`.

## 📖 About This File

This file contains:
- **Prerequisites check** - Required tools and software
- **10 detailed setup steps** - From project initialization to validation
- **Configuration-aware instructions** - Adapts based on `project_type` and configuration flags
- **Validation steps** - Verify everything works correctly

**AI Instructions**: 
1. **Ensure you have read** `react-native-configuration.md` first to understand `project_type` and settings (if you haven't, read it now)
2. **Ensure you have read** `react-native-ai-instructions.md` to understand mandatory behavior rules (if you haven't, read it now)
3. **Follow these steps in EXACT order** - do not skip or jump ahead
4. **Adapt behavior** based on `project_type` ("new", "existing", or "auto-detect") from `react-native-configuration.md`

---

## ✅ Prerequisites Check

**AI Instructions**: Before proceeding, verify these prerequisites are installed. If any are missing, inform the user.

- [ ] **Node.js** (version 18 or higher) - Check with: `node --version`
- [ ] **npm** or **yarn** or **pnpm** - Check with: `npm --version` or `yarn --version`
- [ ] **Git** - Check with: `git --version`
- [ ] **React Native CLI** or **Expo CLI** - Check with: `npx react-native --version` or `npx expo --version`
- [ ] **GitHub repository** with branch protection enabled (for CI/CD)
- [ ] **VS Code** or **Cursor IDE** installed
- [ ] **GitHub Copilot** subscription (for Copilot) or **Cursor** license

**For iOS Development (macOS only)**:
- [ ] **Xcode** (latest version)
- [ ] **CocoaPods** - Check with: `pod --version`

**For Android Development**:
- [ ] **Android Studio**
- [ ] **Android SDK** configured
- [ ] **JAVA_HOME** environment variable set

---

## 🛠️ Step 1: Initialize Project Structure

**⚠️ AI REMINDER**: Before starting, review `react-native-ai-instructions.md` for Critical AI Behavior Rules. Verify each file creation, check for errors, and only proceed to Step 2 after this step is fully complete and verified.

**AI Instructions - Configuration Check Process**:
1. **FIRST**: Read `project_type` from `react-native-configuration.md`
2. **SECOND**: Check for `.react-native-ecosystem.config.yaml` in project root
   - If exists: Read and parse it (this overrides inline config)
   - If not exists: Use inline configuration from `react-native-configuration.md`
3. **THIRD**: Check which configuration files already exist (if `project_type` is "existing" or "auto-detect"):
   - `.eslintrc*` (any variant: .js, .json, .yaml, .yml)
   - `.prettierrc*` (any variant: .json, .js, .yaml, .yml, or in package.json)
   - `tsconfig.json`
   - `.editorconfig`
   - `.vscode/settings.json`
   - `.vscode/extensions.json`
   - `.husky/pre-commit`
   - `.github/workflows/ci.yml`
4. **FOURTH**: For each file to create/update:
   - **If file exists** (and `project_type` is "existing" or auto-detect found it): 
     * Read the entire existing file content
     * Compare with recommended configuration
     * Identify differences and conflicts
     * Merge intelligently (preserve user customizations)
     * Report what will be changed before making changes
   - **If file doesn't exist**: 
     * Create with recommended configuration
     * Apply any customizations from config file if specified
5. **FIFTH**: Respect configuration flags:
   - Only create files for enabled tools (`enable_eslint`, `enable_prettier`, etc.)
   - Only include extensions marked as `enabled: true`
   - Apply config overrides from `.react-native-ecosystem.config.yaml` if present
6. **SIXTH**: After creating/updating each file: Verify it exists and has correct content
7. **SEVENTH**: If any error occurs: STOP immediately, report the error, and wait for user guidance
8. **EIGHTH**: Only proceed to Step 2 after ALL files in this step are created/updated and verified

**Merging Strategy for Existing Configs** (see `react-native-ai-instructions.md` for details):
- **ESLint**: Merge `extends` arrays, merge `rules` objects (user rules take precedence), preserve `plugins`
- **Prettier**: Merge options (user options override defaults), preserve custom ignore patterns
- **TypeScript**: Merge `compilerOptions` (user options override), preserve `include`/`exclude` arrays
- **VS Code Settings**: Deep merge settings object (user settings override defaults)
- **Extensions**: Merge arrays, remove duplicates, preserve user-added extensions

### 1.1 Create Base Configuration Files

Create these files in the project root (or update existing ones):

**Files to create/update:**
- `.editorconfig`
- `.prettierrc`
- `.prettierignore`
- `.eslintrc.js` (or `.eslintrc.json`) - only if `enable_eslint: true`
- `.eslintignore` - only if `enable_eslint: true`
- `tsconfig.json` - only if `enable_typescript: true`
- `.vscode/settings.json`
- `.vscode/extensions.json`
- `.github/workflows/ci.yml` - only if `auto_setup_ci: true`
- `.husky/pre-commit` - only if `enable_husky: true`
- `CONTEXT_GUIDE.md` - only if `create_context_files: true`
- `AI_USAGE_POLICY.md` - only if `create_context_files: true`
- `prompts.md` (optional) - only if `create_context_files: true`

**AI Action**: 
- Check for existing files first (if `project_type` is "existing" or "auto-detect")
- For new projects: Generate all files with appropriate React Native configurations
- For existing projects: Read existing configs, merge recommended settings, preserve custom rules

---

## 📦 Step 2: Install Dependencies

**⚠️ AI REMINDER**: Execute commands one at a time. After EACH command, check the exit code and output for errors. If ANY command fails, STOP immediately and report the error. Do NOT proceed to next command or step until the error is resolved.

**AI Instructions - Configuration-Aware Installation**:
1. **FIRST**: Check configuration (you should have already read `react-native-configuration.md`):
   - Use configuration from `react-native-configuration.md` for enabled tools
   - Read `.react-native-ecosystem.config.yaml` if it exists (overrides inline config)
   - Check `package.json` to see what's already installed
2. **SECOND**: Build dependency list based on enabled tools:
   - Only install dependencies for tools that are `enabled: true`
   - Skip if tool is disabled or flag is `false`
   - Check if dependencies already exist in `package.json` (avoid redundant installs)
3. **THIRD**: Check for custom dependencies:
   - If `.react-native-ecosystem.config.yaml` exists, check `dependencies.custom_dev_dependencies`
   - Add custom dependencies to installation list
   - Exclude any packages listed in `dependencies.exclude`
4. **FOURTH**: Execute installation commands conditionally:
   - Group by tool category
   - Install only what's needed based on configuration
   - After each command: Verify it completed successfully (check exit code, no error messages)
5. **FIFTH**: If installation fails: Report the exact error, stop execution, wait for user guidance
6. **SIXTH**: Only proceed to Step 3 after ALL dependencies are installed and verified

### 2.1 Core Development Dependencies

**Conditional Installation** (only install if tool is enabled):

```bash
# Install linting tools (only if enable_eslint: true)
# Check package.json first - skip if already installed
npm install --save-dev eslint prettier eslint-config-prettier eslint-plugin-react eslint-plugin-react-native eslint-plugin-react-hooks

# Install TypeScript support (only if enable_typescript: true)
# Check package.json first - skip if already installed
npm install --save-dev typescript @types/react @types/react-native @typescript-eslint/parser @typescript-eslint/eslint-plugin

# Install Git hooks (only if enable_husky: true AND enable_lint_staged: true)
# Check package.json first - skip if already installed
npm install --save-dev husky lint-staged

# Install testing framework (only if enable_jest: true)
# Check package.json first - skip if already installed
npm install --save-dev jest @testing-library/react-native @testing-library/jest-native
```

**AI Action**: 
- Check `package.json` for existing dependencies before installing
- Only run install commands for enabled tools
- If `.react-native-ecosystem.config.yaml` exists, also install `dependencies.custom_dev_dependencies`
- Skip packages listed in `dependencies.exclude`

### 2.2 Initialize Husky

```bash
# Initialize Husky (only if enable_husky: true)
npx husky install

# Make pre-commit hook executable (Unix/Mac)
chmod +x .husky/pre-commit
```

**AI Action**: If `auto_install_dependencies: true` and `enable_husky: true`, execute these commands. Otherwise, display them for the user to run.

---

## 🎨 Step 3: Code Style & Linting Configuration

**AI Instructions**: Create configuration files with React Native-specific settings. Only create files for enabled tools.

### 3.1 Create `.editorconfig`

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 2

[*.md]
trim_trailing_whitespace = false

[*.{json,yml,yaml}]
indent_size = 2

[*.{js,jsx,ts,tsx}]
indent_size = 2
```

### 3.2 Create `.prettierrc` (only if `enable_prettier: true`)

```json
{
  "semi": true,
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "trailingComma": "es5",
  "arrowParens": "avoid",
  "bracketSpacing": true,
  "endOfLine": "lf"
}
```

**AI Action**: Apply any customizations from `config_overrides.prettier.options` if present.

### 3.3 Create `.prettierignore` (only if `enable_prettier: true`)

```
node_modules/
ios/
android/
.expo/
.expo-shared/
dist/
build/
coverage/
*.log
.DS_Store
```

### 3.4 Create `.eslintrc.js` (only if `enable_eslint: true`)

```javascript
module.exports = {
  root: true,
  extends: [
    'eslint:recommended',
    'plugin:react/recommended',
    'plugin:react-native/all',
    'plugin:react-hooks/recommended',
    'prettier',
  ],
  parser: '@typescript-eslint/parser', // Remove if not using TypeScript
  parserOptions: {
    ecmaFeatures: {
      jsx: true,
    },
    ecmaVersion: 2020,
    sourceType: 'module',
  },
  plugins: ['react', 'react-native', 'react-hooks', '@typescript-eslint'], // Remove @typescript-eslint if not using TS
  rules: {
    'react/react-in-jsx-scope': 'off', // Not needed in React Native
    'react/prop-types': 'warn',
    'no-console': 'warn',
    'react-native/no-unused-styles': 'warn',
    'react-native/split-platform-components': 'warn',
    'react-native/no-inline-styles': 'warn',
    'react-native/no-color-literals': 'warn',
  },
  settings: {
    react: {
      version: 'detect',
    },
  },
  env: {
    'react-native/react-native': true,
    es6: true,
    node: true,
    jest: true,
  },
};
```

**AI Action**: Apply any customizations from `config_overrides.eslint.rules` and `config_overrides.eslint.extends` if present.

### 3.5 Create `.eslintignore` (only if `enable_eslint: true`)

```
node_modules/
ios/
android/
.expo/
.expo-shared/
dist/
build/
coverage/
*.log
```

### 3.6 Create `tsconfig.json` (only if `enable_typescript: true`)

```json
{
  "compilerOptions": {
    "target": "esnext",
    "module": "commonjs",
    "lib": ["esnext"],
    "jsx": "react-native",
    "strict": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["src/**/*", "App.tsx", "index.js"],
  "exclude": ["node_modules", "ios", "android", "dist", "build"]
}
```

**AI Action**: Apply any customizations from `config_overrides.typescript.compilerOptions` if present.

**AI Action**: Create all configuration files above with React Native-optimized settings, respecting enabled flags and applying overrides.

---

## 🔧 Step 4: Workspace Configuration

**AI Instructions**: Create VS Code/Cursor workspace settings for consistent editor behavior.

### 4.1 Create `.vscode/settings.json`

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "github.copilot.enable": {
    "*": true
  },
  "github.copilot.inlineSuggest.enable": true,
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[javascriptreact]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[typescriptreact]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "files.exclude": {
    "**/.git": true,
    "**/.DS_Store": true
  },
  "search.exclude": {
    "**/node_modules": true,
    "**/ios/Pods": true,
    "**/android/build": true
  }
}
```

**AI Action**: Apply any customizations from `config_overrides.vscode_settings.settings` if present.

### 4.2 Create `.vscode/extensions.json`

**AI Instructions**: 
1. **Check existing file**: Read `.vscode/extensions.json` if it exists
2. **Check configuration** (you should have already read `react-native-configuration.md`): 
   - If `.react-native-ecosystem.config.yaml` exists, use `vscode_extensions` section
   - Otherwise, use inline `extensions` flags from `react-native-configuration.md`
3. **Build recommendations array**:
   - Start with existing extensions if file exists
   - Add extensions based on configuration flags (`extensions.eslint`, `extensions.prettier`, etc.)
   - Only include extensions where `enabled: true` or flag is `true`
   - Remove duplicates
   - Preserve any custom extensions user already has
4. **Merge strategy**: Combine existing + configured extensions, remove duplicates

**Default Template** (use as base, customize based on config):
```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",           // Include if extensions.eslint: true
    "esbenp.prettier-vscode",           // Include if extensions.prettier: true
    "editorconfig.editorconfig",        // Include if extensions.editorconfig: true
    "eamodio.gitlens",                  // Include if extensions.gitlens: true
    "github.copilot",                   // Include if extensions.copilot: true
    "snyk-security.snyk-vulnerability-scanner", // Include if extensions.snyk: true
    "ms-vscode.vscode-typescript-next", // Include if extensions.typescript: true AND enable_typescript: true
    "orta.vscode-jest"                  // Include if extensions.jest: true AND enable_jest: true
  ]
}
```

**Extension ID Reference**:
- ESLint: `dbaeumer.vscode-eslint`
- Prettier: `esbenp.prettier-vscode`
- EditorConfig: `editorconfig.editorconfig`
- GitLens: `eamodio.gitlens`
- Copilot: `github.copilot`
- Snyk: `snyk-security.snyk-vulnerability-scanner`
- TypeScript: `ms-vscode.vscode-typescript-next`
- Jest: `orta.vscode-jest`

### 4.3 Create `.cursor/settings` (only if `create_cursor_settings: true`)

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "cursor.aiContextFiles": [
    "CONTEXT_GUIDE.md",
    "AI_USAGE_POLICY.md"
  ]
}
```

**AI Action**: Create workspace configuration files. Note: `.vscode/settings.json` can be overridden locally by developers.

---

## 🪝 Step 5: Git Hooks Setup

**AI Instructions**: If `auto_setup_hooks: true` and `enable_husky: true`, create Husky pre-commit hook and update package.json.

### 5.1 Create `.husky/pre-commit`

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"

npx --no-install lint-staged
```

### 5.2 Update `package.json`

Add these scripts and configuration (merge with existing, don't overwrite):

```json
{
  "scripts": {
    "lint": "eslint . --ext .js,.jsx,.ts,.tsx",
    "lint:fix": "eslint . --ext .js,.jsx,.ts,.tsx --fix",
    "format": "prettier --write \"**/*.{js,jsx,ts,tsx,json,md}\"",
    "format:check": "prettier --check \"**/*.{js,jsx,ts,tsx,json,md}\"",
    "typecheck": "tsc --noEmit",
    "test": "jest",
    "test:watch": "jest --watch",
    "prepare": "husky install"
  },
  "lint-staged": {
    "**/*.{js,jsx,ts,tsx}": [
      "eslint --fix",
      "prettier --write",
      "git add"
    ],
    "**/*.{json,md,css,scss}": [
      "prettier --write",
      "git add"
    ]
  }
}
```

**AI Action**: 
- Read existing `package.json` first
- Merge scripts (add missing ones, preserve existing)
- Merge lint-staged config (preserve existing rules)
- Create `.husky/pre-commit` file and update `package.json` with scripts and lint-staged configuration

---

## 🚀 Step 6: CI/CD Setup (GitHub Actions)

**AI Instructions**: If `auto_setup_ci: true`, create CI workflow file. Include React Native-specific jobs.

### 6.1 Create `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  lint:
    name: Lint and Format Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run ESLint
        run: npm run lint
      
      - name: Check Prettier formatting
        run: npm run format:check

  typecheck:
    name: TypeScript Type Check
    runs-on: ubuntu-latest
    if: ${{ hashFiles('tsconfig.json') != '' }}
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run type check
        run: npm run typecheck

  test:
    name: Run Tests
    runs-on: ubuntu-latest
    needs: [lint]
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run tests
        run: npm test -- --coverage --watchAll=false

  security-audit:
    name: Security Audit
    runs-on: ubuntu-latest
    if: ${{ auto_setup_security == true }}
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run npm audit
        run: npm audit --audit-level=moderate
        continue-on-error: false

  codeql:
    name: CodeQL Analysis
    runs-on: ubuntu-latest
    if: ${{ skip_codeql == false }}
    permissions:
      security-events: write
      actions: read
      contents: read
    steps:
      - uses: actions/checkout@v4
      
      - name: Initialize CodeQL
        uses: github/codeql-action/init@v2
        with:
          languages: javascript
      
      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v2
```

**AI Action**: 
- If existing workflow exists, read it first
- Add new jobs or enhance existing ones
- Create CI workflow file with React Native-appropriate jobs

---

## 🔒 Step 7: Security Setup

**AI Instructions**: If `auto_setup_security: true`, create security configuration files.

### 7.1 Create `.github/dependabot.yml` (only if `skip_dependabot: false`)

```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "daily"
    open-pull-requests-limit: 10
    reviewers:
      - "team-leads"
    labels:
      - "dependencies"
      - "security"
```

### 7.2 Create `security/README.md`

**AI Instructions**: Create a security guidelines file covering:
- Automated security scanning (CodeQL, Snyk, npm audit)
- Secret management best practices
- React Native-specific security considerations (use `react-native-config` for env vars)

**AI Action**: Create security configuration files if flags are enabled.

---

## 🐳 Step 8: Dev Container Setup (Optional)

**AI Instructions**: If `auto_setup_devcontainer: true`, create dev container configuration.

### 8.1 Create `.devcontainer/devcontainer.json`

```json
{
  "name": "React Native Dev Container",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:18",
  "features": {
    "ghcr.io/devcontainers/features/git:1": {}
  },
  "postCreateCommand": "npm ci",
  "forwardPorts": [8081, 19000, 19001, 19002],
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode",
        "github.copilot",
        "ms-vscode.vscode-typescript-next"
      ],
      "settings": {
        "editor.formatOnSave": true,
        "editor.defaultFormatter": "esbenp.prettier-vscode"
      }
    }
  },
  "remoteUser": "node"
}
```

**Note**: Dev containers may have limitations with iOS/Android simulators. Consider this for web-only development or CI environments.

**AI Action**: Create dev container configuration if flag is enabled.

---

## 📝 Step 9: Context Files for AI

**AI Instructions**: If `create_context_files: true`, create context guide and AI usage policy.

### 9.1 Create `CONTEXT_GUIDE.md`

**AI Instructions**: Create a project context guide with:
- **Project Overview**: 1-paragraph description of app purpose, platforms, and main features
- **Key Folders**: Document `src/` structure (components, screens, services, utils, hooks, navigation, store), `ios/`, `android/`, `__tests__/`
- **Coding Conventions**: Naming (PascalCase/camelCase), file structure, error handling, logging, state management, styling
- **Architectural Patterns**: Navigation library, API layer, state management, business logic organization
- **What to Avoid**: No direct API calls in components, no hardcoded secrets, no inline styles, no console.log in production, platform checks required

### 9.2 Create `AI_USAGE_POLICY.md`

**AI Instructions**: Create an AI usage policy covering:
- **Code Review**: Always review AI-generated code, run tests/linting
- **Security**: Never paste secrets/PII, use placeholders, run security scans
- **Code Quality**: Follow project conventions, verify TypeScript types, React Native best practices
- **PR Guidelines**: Label AI-heavy PRs, request extra reviewers, document significant AI logic
- **Reviewer Guidance**: Extra attention to AI code, verify logic, check security, ensure test coverage
- **Best Practices**: Use for boilerplate not critical logic, test thoroughly, keep prompts specific

### 9.3 Create `prompts.md` (Optional)

**AI Instructions**: Create a prompts reference file with example prompts for:
- Setup & Configuration (components, ESLint rules)
- Component Development (reusable components, unit tests)
- Navigation (React Navigation setup)
- API Integration (service creation)
- Refactoring (extracting hooks, logic separation)
- Testing (integration tests, test coverage)

**AI Action**: Create all context files with placeholders for project-specific information.

---

## ✅ Step 10: Validation & Testing

**AI Instructions**: After setup, run validation commands to verify everything works.

### 10.1 Validation Checklist

```bash
# 1. Verify dependencies installed
npm list --depth=0

# 2. Run linting (if enable_eslint: true)
npm run lint

# 3. Check formatting (if enable_prettier: true)
npm run format:check

# 4. Run type check (if enable_typescript: true)
npm run typecheck

# 5. Run tests (if enable_jest: true)
npm test

# 6. Verify Git hooks (if enable_husky: true)
git add .
git commit -m "test: verify pre-commit hooks"  # Should trigger lint-staged
```

### 10.2 Test Pre-commit Hook

Create a test file with intentional issues:

```javascript
// test-lint.js
const unused = "test";
console.log("test");
```

Try to commit this file. The pre-commit hook should catch linting errors.

**AI Action**: Provide validation commands and guide user through testing.

---

## 🔗 Related Files

- **[react-native-configuration.md](./react-native-configuration.md)** - Configuration options (read first!)
- **[react-native-ai-instructions.md](./react-native-ai-instructions.md)** - AI behavior rules and guidelines
- **[react-native-setup-instruction.md](./react-native-setup-instruction.md)** - Overview and navigation

---

**Last Updated**: [AI: Add current date]  
**Maintained By**: Development Team

