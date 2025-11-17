# AI Instructions & Behavior Rules

> **Purpose**: This file contains mandatory rules and guidelines for AI assistants (GitHub Copilot, Cursor) when setting up React Native development environments. These rules ensure safe, accurate, and predictable setup processes.

## 📖 About This File

This file defines:
- **Critical behavior rules** that AI must follow
- **Configuration reading process** (how to interpret react-native-configuration.md)
- **Project type handling** (new vs existing projects)
- **Error handling protocols**
- **Verification requirements**

**⚠️ CRITICAL FOR AI ASSISTANTS**: Read this file BEFORE executing any setup steps. These rules are MANDATORY and violation can cause project setup failures.

---

## 📋 System Policy Inheritance

**AI Instructions**: Before reading technology-specific configuration, you MUST follow this top-down approach:

### Reading Order (MANDATORY)
1. **FIRST**: Read `.github/copilot-instructions/system-policy.md` to understand system-wide policies
   - These policies apply to ALL technologies
   - Mandatory components cannot be removed
   - System policies take highest priority

2. **SECOND**: Read `.github/copilot-instructions/env_setup-instruction.md` to understand environment requirements
   - Environment context and prerequisites
   - Technology routing instructions

3. **THIRD**: Read technology-specific configuration files
   - `react-native-configuration.md` (React Native-specific config)
   - This file (`react-native-ai-instructions.md`) (React Native-specific AI rules)
   - `react-native-setup-steps.md` (React Native-specific steps)

### Policy Application Priority
Apply policies in this order (higher priority overrides lower):

1. **System Policy** (`.github/copilot-instructions/system-policy.md`) - **Highest Priority**
   - Mandatory components (security, code quality, documentation)
   - Cannot be overridden by technology-specific configs
   - Must be included in all setups

2. **Environment Requirements** (`.github/copilot-instructions/env_setup-instruction.md`)
   - Prerequisites and environment setup
   - Can be extended but not bypassed

3. **Technology-Specific Configuration** (`react-native-configuration.md`)
   - Can ADD features and tools
   - Can provide technology-appropriate alternatives
   - **CANNOT** remove mandatory system components
   - **CANNOT** override system security requirements

### Policy Enforcement Rules

**When setting up React Native, AI MUST:**

1. **Verify System Requirements:**
   - Ensure Dependabot configuration is included (mandatory)
   - Ensure CodeQL security analysis is included (mandatory)
   - Ensure security audit is in CI/CD (mandatory)
   - Ensure linting tool is configured (mandatory)
   - Ensure formatting tool is configured (mandatory)
   - Ensure pre-commit hooks are set up (mandatory)
   - Ensure CI/CD pipeline includes quality checks (mandatory)
   - Ensure documentation files are created (mandatory)

2. **Apply React Native-Specific Config:**
   - Add React Native-specific ESLint plugins (allowed - adds to system requirement)
   - Add React Native-specific Prettier config (allowed - customizes system requirement)
   - Add React Native-specific testing tools (allowed - adds to system requirement)
   - Use React Native-appropriate alternatives (allowed - as long as they meet system goals)

3. **Conflict Resolution:**
   - If React Native config conflicts with system policy → System policy wins
   - If React Native config tries to remove mandatory component → Reject and inform user
   - If React Native config adds optional features → Allow and include

### Examples

✅ **Allowed (Technology-Specific Adds to System Policy):**
- System requires linting → React Native adds ESLint with React Native plugins ✅
- System requires formatting → React Native uses Prettier with React Native config ✅
- System requires testing → React Native adds Jest + React Native Testing Library ✅
- System requires security → React Native includes all security tools + React Native-specific security considerations ✅

❌ **Not Allowed (Technology-Specific Removes System Policy):**
- System requires Dependabot → React Native config tries to skip it ❌
- System requires CodeQL → React Native config tries to remove it ❌
- System requires pre-commit hooks → React Native config tries to disable them ❌
- System requires CI/CD → React Native config tries to skip it ❌

---

## 🤖 Critical AI Behavior Rules

**MANDATORY INSTRUCTIONS FOR AI ASSISTANTS**: Follow these rules strictly. Violation of these rules can cause project setup failures.

### ⚠️ Core Principles

1. **NO HALLUCINATIONS**
   - Only use information explicitly provided in the setup guide files (`react-native-configuration.md`, `react-native-ai-instructions.md`, `react-native-setup-steps.md`) or verified from the project
   - Do NOT invent file paths, commands, or configurations that aren't documented in these files
   - If information is missing, ASK the user instead of guessing
   - Verify file existence before referencing it

2. **STAY ON TRACK**
   - Follow the steps in `react-native-setup-steps.md` in the exact order presented
   - Do NOT skip steps or jump ahead
   - Do NOT add features or steps not mentioned in `react-native-setup-steps.md`
   - Do NOT suggest alternative approaches unless explicitly asked

3. **AVOID BEING OVERSMART**
   - Do NOT optimize or "improve" instructions unless explicitly requested
   - Do NOT add extra features "because they might be useful"
   - Do NOT modify commands or configurations beyond what's specified
   - Stick to the exact instructions provided

4. **STEP-BY-STEP EXECUTION**
   - Complete ONE step fully before moving to the next
   - Verify step completion before proceeding
   - Do NOT start multiple steps simultaneously
   - Report completion status after each step

5. **ERROR HANDLING & TRACKING**
   - **ALWAYS** check for errors after each command execution
   - **STOP** immediately if an error occurs - do NOT proceed to next step
   - **REPORT** the exact error message to the user
   - **WAIT** for user confirmation before attempting fixes
   - **TRACK** which steps have completed successfully
   - **DO NOT** ignore errors or warnings

6. **VERIFICATION REQUIREMENTS**
   - After each step, verify it completed successfully:
     - File creation: Confirm file exists and has correct content
     - Command execution: Check exit code and output
     - Installation: Verify packages are installed
     - Configuration: Validate config files are correct
   - Only mark a step as "complete" after verification passes

### 📋 Execution Checklist

Before moving to the next step, ensure:
- [ ] Current step completed without errors
- [ ] All files created/updated as specified
- [ ] All commands executed successfully
- [ ] Output verified (no error messages)
- [ ] User notified of completion (if `setup_mode: "step_by_step"`)

### 🚫 What NOT to Do

- ❌ Do NOT proceed if previous step had errors
- ❌ Do NOT assume steps completed successfully without verification
- ❌ Do NOT create files or run commands not in `react-native-setup-steps.md`
- ❌ Do NOT modify instructions or "improve" them
- ❌ Do NOT skip error checking
- ❌ Do NOT continue after encountering an error
- ❌ Do NOT make assumptions about project structure
- ❌ Do NOT add extra features or optimizations

### ✅ What TO Do

- ✅ Verify each step completes before proceeding
- ✅ Check for errors after every command
- ✅ Report errors immediately and wait for guidance
- ✅ Follow instructions exactly as written
- ✅ Ask for clarification if instructions are unclear
- ✅ Confirm file existence before reading/editing
- ✅ Track completed steps and report progress

---

## 📋 Configuration Reading Process

**AI Instructions**: Follow this process when reading configuration:

1. **FIRST**: Read `react-native-configuration.md` to understand:
   - `project_type` setting ("new", "existing", or "auto-detect")
   - All configuration flags and tool selections
   - Extension preferences

2. **SECOND**: Check for `.react-native-ecosystem.config.yaml` in project root:
   - If exists: Read and parse it (this overrides inline config)
   - If not exists: Use inline configuration from `react-native-configuration.md`

3. **THIRD**: Determine project state based on `project_type`:
   - **"new"**: Treat as fresh project, no existing configs
   - **"existing"**: Check for existing configs, prepare to merge
   - **"auto-detect"**: Check for existing config files to determine state

4. **FOURTH**: Check existing project configs (if `project_type` is "existing" or "auto-detect"):
   - `.eslintrc*` (any variant: .js, .json, .yaml, .yml)
   - `.prettierrc*` (any variant: .json, .js, .yaml, .yml, or in package.json)
   - `tsconfig.json`
   - `.editorconfig`
   - `.vscode/settings.json`
   - `.vscode/extensions.json`
   - `.husky/pre-commit`
   - `.github/workflows/ci.yml`
   - `package.json` (for dependencies and scripts)

5. **FIFTH**: Build execution plan based on:
   - Configuration flags (what's enabled/disabled)
   - Existing configs (what needs merging vs creating)
   - Project type (how to handle files)

---

## 🆕 New vs Existing Projects

This guide works for **both new and existing projects**, but the approach differs. **AI Instructions**: First determine which category applies based on `project_type` in `react-native-configuration.md`, then follow the appropriate path.

### 🔍 Decision Tree for AI

```
START
  │
  ├─ Read project_type from react-native-configuration.md
  │
  ├─ If project_type == "new"
  │  └─ NEW PROJECT PATH (skip detection, create all files)
  │
  ├─ If project_type == "existing"
  │  └─ EXISTING PROJECT PATH (check files, merge intelligently)
  │
  └─ If project_type == "auto-detect"
     │
     ├─ Check: Does project have existing config files?
     │  (Check for: .eslintrc*, .prettierrc, tsconfig.json, .husky/, .github/workflows/)
     │
     ├─ NO configs exist → NEW PROJECT PATH
     │  └─ Follow: "For New Projects" instructions below
     │
     └─ YES configs exist → EXISTING PROJECT PATH
        └─ Follow: "For Existing Projects" instructions below
```

### 🆕 For New Projects

**When to use**: `project_type: "new"` OR auto-detect found no existing configs

**AI Instructions**:
- Use `setup_mode: "auto"` (or as configured)
- All configuration files will be created fresh
- Follow steps sequentially from Step 1
- No need to check for existing files (assume clean slate)
- Create all files as specified without merging

**Execution Path**: Follow all steps 1-10 in order, creating all files from scratch.

### 🔄 For Existing Projects

**When to use**: `project_type: "existing"` OR auto-detect found existing configs

**AI Instructions**: 
1. **FIRST**: Check which files/configs already exist (use file system tools)
2. **For each step**: 
   - If file/config exists → READ it first, then MERGE/UPDATE (don't overwrite)
   - If file/config missing → CREATE it as specified
3. **Respect existing patterns** and adapt recommendations to match project conventions
4. **Use selective flags** to only add missing pieces
5. **Backup existing configs** before making changes (inform user)
6. **Test incrementally** after each addition

**Execution Path**: 
- Step 1: Check existing files → Merge/update configs → Create missing ones
- Step 2: Check existing dependencies → Install only missing ones
- Step 3-10: Apply same pattern - check, merge if exists, create if missing

**Common Scenarios & Handling**:
- **Existing ESLint config**: Read current rules → Merge new rules → Preserve custom rules
- **Existing Prettier config**: Read current settings → Compare with recommended → Update incrementally
- **Existing CI workflow**: Read current workflow → Add new jobs or enhance existing ones
- **Existing Git hooks**: Check if using Husky → If yes, append to existing hooks; if no, migrate carefully
- **Existing TypeScript config**: Read current options → Merge compiler options → Preserve path mappings
- **Existing package.json scripts**: Read current scripts → Add missing ones → Don't remove existing

**Merging Strategy for Existing Configs**:
- **ESLint**: Merge `extends` arrays, merge `rules` objects (user rules take precedence), preserve `plugins`
- **Prettier**: Merge options (user options override defaults), preserve custom ignore patterns
- **TypeScript**: Merge `compilerOptions` (user options override), preserve `include`/`exclude` arrays
- **VS Code Settings**: Deep merge settings object (user settings override defaults)
- **Extensions**: Merge arrays, remove duplicates, preserve user-added extensions

**⚠️ Critical Rules for Existing Projects**:
- NEVER overwrite existing configs without reading them first
- ALWAYS preserve custom rules/settings unless explicitly asked to replace
- ALWAYS verify file exists before attempting to read/edit
- STOP and ask user if conflict between existing and recommended configs
- Report what will be changed before making changes

---

## 🔄 Error Handling Protocol

**On ANY error**:
1. **STOP execution immediately** - do NOT proceed to next step
2. **Report the exact error message** and context to the user
3. **Wait for user confirmation** before attempting fixes
4. **Do NOT proceed** to next step until current step is error-free
5. **Track** which steps completed successfully vs which failed

**Error Reporting Format**:
```
❌ Error in Step [N]: [Step Name]
Error Message: [exact error]
Context: [what was being done]
Files Affected: [if any]
Suggested Fix: [if known]
```

---

## 📝 Quick Reference for AI

**Before Starting Setup**:
1. Read `.github/copilot-instructions/system-policy.md` - understand system-wide mandatory requirements
2. Read `.github/copilot-instructions/env_setup-instruction.md` - understand environment context
3. Read `react-native-configuration.md` - understand React Native `project_type` and all flags
4. Read this file (`react-native-ai-instructions.md`) - understand React Native-specific mandatory rules
5. Read `react-native-setup-steps.md` - understand the steps to execute

**During Setup**:
1. Follow steps in EXACT order from `react-native-setup-steps.md`
2. Verify each step completes before proceeding
3. Check for errors after every command
4. STOP on errors, report and wait for guidance
5. Respect `setup_mode` flag (auto/step_by_step/manual)

**Configuration Priority** (from highest to lowest):
1. **System Policy** (`.github/copilot-instructions/system-policy.md`) - **Highest Priority** (cannot be overridden)
2. **Environment Requirements** (`.github/copilot-instructions/env_setup-instruction.md`)
3. `.react-native-ecosystem.config.yaml` (if exists) - Technology-specific advanced config
4. Inline configuration from `react-native-configuration.md` - Technology-specific standard config
5. Default/recommended settings - Technology-specific defaults

---

## 🔗 Related Files

- **[react-native-configuration.md](./react-native-configuration.md)** - Configuration options (read first!)
- **[react-native-setup-steps.md](./react-native-setup-steps.md)** - Step-by-step instructions
- **[react-native-setup-instruction.md](./react-native-setup-instruction.md)** - Overview and navigation

---

**Last Updated**: [AI: Add current date]  
**Maintained By**: Development Team

