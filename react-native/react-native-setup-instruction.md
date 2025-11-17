# React Native Developer Ecosystem Setup Guide

> **Purpose**: This guide helps developers set up a consistent React Native development environment that works seamlessly with GitHub Copilot or Cursor IDE. When added to chat context, AI assistants can follow these instructions step-by-step with minimal human intervention.

## ⚠️ CRITICAL INSTRUCTIONS FOR AI ASSISTANTS

**MANDATORY**: This guide follows a top-down approach. When this file is referenced, you MUST read files in the following priority order:

### System-Wide Policies (Read FIRST - Highest Priority)
1. **IMMEDIATELY read `.github/copilot-instructions/system-policy.md`** - Contains system-wide policies that apply to ALL technologies (MANDATORY)
2. **IMMEDIATELY read `.github/copilot-instructions/env_setup-instruction.md`** - Contains environment setup requirements and context

### Technology-Specific Files (Read SECOND)
3. **IMMEDIATELY read `react-native-configuration.md`** - Contains React Native-specific configuration options
4. **IMMEDIATELY read `react-native-ai-instructions.md`** - Contains React Native-specific AI behavior rules
5. **IMMEDIATELY read `react-native-setup-steps.md`** - Contains React Native-specific setup instructions

**File Locations**: 
- System files: `.github/copilot-instructions/` directory
- Technology files: Same directory as this file (`react-native/`)

**To find the files**:
1. **System files** (read first):
   - `.github/copilot-instructions/system-policy.md`
   - `.github/copilot-instructions/env_setup-instruction.md`
2. **Technology files** (read second):
   - Determine the directory of this file (e.g., if this is `react-native/react-native-setup-instruction.md`, the directory is `react-native/`)
   - Read the following files from that same directory:
     - `[directory]/react-native-configuration.md`
     - `[directory]/react-native-ai-instructions.md`
     - `[directory]/react-native-setup-steps.md`

**Example**: If this file is at `react-native/react-native-setup-instruction.md`, read in this order:
1. `.github/copilot-instructions/system-policy.md` (system-wide policies)
2. `.github/copilot-instructions/env_setup-instruction.md` (environment context)
3. `react-native/react-native-configuration.md` (React Native config)
4. `react-native/react-native-ai-instructions.md` (React Native AI rules)
5. `react-native/react-native-setup-steps.md` (React Native steps)

Use file system tools (read_file, list_dir) to locate and read these files.

**Execution Order**:
1. Read `system-policy.md` → Understand mandatory system-wide requirements
2. Read `env_setup-instruction.md` → Understand environment context
3. Read `react-native-configuration.md` → Understand React Native `project_type` and settings
4. Read `react-native-ai-instructions.md` → Understand React Native-specific mandatory rules
5. Read `react-native-setup-steps.md` → Execute steps based on `project_type` and system policies

**Priority Application**:
- **System policies** (cannot be overridden) - Apply first
- **Environment requirements** (must be met) - Apply second
- **Technology-specific configs** (can add to but not remove from system policies) - Apply third

**Do NOT proceed with any setup steps until you have read all files above in the correct order.**

---

## 📖 About This Guide

This setup guide is organized into multiple files for clarity and maintainability:

- **`react-native-configuration.md`** - Configuration options and customization settings (start here!)
- **`react-native-ai-instructions.md`** - Rules and guidelines for AI assistants
- **`react-native-setup-steps.md`** - Detailed step-by-step setup instructions

## 🚀 Quick Start

### Option 1: Reference Only Main File (Recommended for AI)

**For AI Assistants**: Simply reference `@react-native-setup-instruction.md` in chat. The AI will automatically read all related files (`react-native-configuration.md`, `react-native-ai-instructions.md`, `react-native-setup-steps.md`) from the same directory.

### Option 2: Add All Files to Context

1. **Read `react-native-configuration.md`** first to understand and customize your setup options
2. **Add all files to your chat context** when working with AI assistants (Copilot/Cursor)
3. **Set `project_type` in react-native-configuration.md** to "new", "existing", or "auto-detect"
4. **Follow the steps** in `react-native-setup-steps.md` (AI will guide you through them)

## 📁 File Structure

```
react-native/
├── react-native-setup-instruction.md    (This file - Overview & Navigation)
├── react-native-configuration.md        (Configuration & Customization)
├── react-native-ai-instructions.md      (AI Behavior Rules & Guidelines)
└── react-native-setup-steps.md          (Step-by-Step Setup Instructions)
```

## 🎯 Goals

- Maintain consistent code formatting and linting across the team
- Use devcontainers (optional) to ensure reproducible environments
- Automate quality checks with CI and pre-commit hooks
- Integrate security scanning to catch vulnerabilities early
- Provide clear context for AI assistants (Copilot/Cursor) to generate better code

## 📋 How to Use

### For Developers

1. **Review Configuration**: Open `react-native-configuration.md` and customize settings for your project
2. **Set Project Type**: Choose "new", "existing", or "auto-detect" based on your project state
3. **Follow Setup Steps**: Use `react-native-setup-steps.md` as a reference or let AI guide you through it
4. **Add to Chat Context**: When using Copilot/Cursor, add all files to chat context for best results

### For AI Assistants

**⚠️ CRITICAL**: If you only have access to this file, you MUST read the other files in the same directory before proceeding:

1. **Read `react-native-configuration.md`** first to understand project settings and `project_type`
2. **Read `react-native-ai-instructions.md`** to understand mandatory behavior rules
3. **Follow `react-native-setup-steps.md`** step-by-step, adapting based on `project_type`:
   - **"new"**: Create all files from scratch
   - **"existing"**: Check existing configs, merge intelligently
   - **"auto-detect"**: Check for existing configs and determine path automatically

**If you cannot access the other files, inform the user that all files must be added to chat context for proper setup.**

## 🔄 Project Type Handling

The setup process adapts based on the `project_type` setting in `react-native-configuration.md`:

- **`"new"`**: Fresh setup, all files created from scratch
- **`"existing"`**: Intelligent merging of existing configs with recommended settings
- **`"auto-detect"`**: Automatically detects project state and chooses appropriate path

See `react-native-configuration.md` for details on setting `project_type`.

## 📚 Additional Resources

### React Native Specific Tools
- **React Native Debugger**: Standalone debugging tool
- **Flipper**: Platform for debugging React Native apps
- **Metro**: JavaScript bundler (included with React Native)

## 🎓 Onboarding Checklist

New developers should complete these steps:

1. [ ] Clone the repository
2. [ ] Install Node.js (v18+)
3. [ ] Install dependencies: `npm ci`
4. [ ] Install VS Code extensions (recommended extensions will prompt)
5. [ ] Open project in VS Code/Cursor
6. [ ] Start Metro bundler: `npm start`
7. [ ] Run app on iOS/Android: `npm run ios` or `npm run android`
8. [ ] Make a test change and commit to verify Git hooks
9. [ ] Read `CONTEXT_GUIDE.md` and `AI_USAGE_POLICY.md` (created during setup)
10. [ ] Run tests: `npm test`

## 🔄 Maintenance

### Monthly Tasks
- Review and update dependencies
- Check security advisories: `npm audit`
- Review Dependabot PRs
- Update ESLint/Prettier rules as needed

### When Adding New Features
- Update `CONTEXT_GUIDE.md` with new patterns
- Add relevant prompts to `prompts.md`
- Ensure new code follows established conventions

## 🆘 Troubleshooting

### Common Issues

**Issue**: Pre-commit hook not running
- **Solution**: Run `npx husky install` and ensure `.husky/pre-commit` is executable

**Issue**: ESLint errors in CI but not locally
- **Solution**: Ensure Node.js version matches CI, clear cache: `npm cache clean --force`

**Issue**: Prettier formatting conflicts
- **Solution**: Run `npm run format` to auto-fix, ensure `.prettierrc` is committed

**Issue**: TypeScript errors after setup
- **Solution**: Verify `tsconfig.json` paths match project structure

---

## 📝 File References

- **[react-native-configuration.md](./react-native-configuration.md)** - All configuration options and customization
- **[react-native-ai-instructions.md](./react-native-ai-instructions.md)** - AI behavior rules and guidelines
- **[react-native-setup-steps.md](./react-native-setup-steps.md)** - Detailed step-by-step setup instructions

---

**Last Updated**: [AI: Add current date]  
**Maintained By**: Development Team

