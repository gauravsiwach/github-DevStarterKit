# System-Wide Development Policy

> **Purpose**: This file defines policies that apply to ALL technology setups. Technology-specific configurations should inherit and respect these policies.

## 🎯 Core Principles

1. **One Technology at a Time**: Developers should focus on setting up one technology/framework per session
2. **Consistent Tooling**: All technologies should use consistent tooling where applicable
3. **Security First**: Security scanning (CodeQL, Dependabot) is mandatory for all projects
4. **Code Quality**: ESLint, Prettier, and testing are standard across all technologies
5. **Top-Down Approach**: System policies defined here take precedence over technology-specific defaults

---

## 📋 Mandatory Components (All Technologies)

### Security (Required)
- ✅ **Dependabot configuration** - Automatic dependency updates
- ✅ **CodeQL security analysis** - Automated security scanning in CI/CD
- ✅ **Security audit** - Regular security audits (npm audit, etc.)

### Code Quality (Required)
- ✅ **Linting** - Technology-appropriate linting tool (ESLint, etc.)
- ✅ **Formatting** - Prettier or equivalent code formatter
- ✅ **Pre-commit hooks** - Husky or equivalent Git hooks
- ✅ **CI/CD pipeline** - Automated quality checks on every push

### Documentation (Required)
- ✅ **README.md** - Setup instructions and project overview
- ✅ **CONTEXT_GUIDE.md** - Context guide for AI assistants (created during setup)
- ✅ **AI_USAGE_POLICY.md** - AI usage guidelines (created during setup)

### Development Environment (Required)
- ✅ **Editor configuration** - VS Code/Cursor settings for consistency
- ✅ **EditorConfig** - Cross-editor configuration
- ✅ **Git configuration** - Proper .gitignore and Git hooks

---

## 🔄 Technology Setup Flow

**Standard Flow:**
1. **Environment Setup** (from `env_setup-instruction.md`)
   - Prerequisites check
   - Editor setup
   - Basic tooling verification

2. **Technology Selection** (user chooses ONE technology)
   - User selects from available technologies
   - AI routes to technology-specific setup

3. **Technology Setup** (from `[technology]/[technology]-setup-instruction.md`)
   - Technology-specific configuration
   - Applies system policies as base
   - Adds technology-specific requirements

4. **Validation** (return to `env_setup-instruction.md`)
   - Verify all system-wide requirements are met
   - Run validation checklist
   - Confirm setup completion

**Important**: Only work on ONE technology setup at a time. Complete one fully before starting another.

---

## ⚠️ Policy Enforcement Rules

### Priority Order
1. **System Policy** (this file) - **Highest Priority**
   - Mandatory components cannot be removed
   - All technologies must include these components

2. **Environment Requirements** (`env_setup-instruction.md`)
   - Must be met before technology setup
   - Can be extended but not bypassed

3. **Technology-Specific Configuration** (`[technology]/[technology]-configuration.md`)
   - Can ADD features and tools
   - Can provide technology-appropriate alternatives
   - **CANNOT** remove mandatory system components
   - **CANNOT** override system security requirements

### Conflict Resolution
- **If conflict exists**: System policy takes precedence
- **Technology-specific configs** can provide alternatives (e.g., different linting tools) as long as they meet the same goals
- **Technology-specific configs** can add optional features beyond mandatory requirements

### Examples

✅ **Allowed:**
- Technology uses ESLint (system) + React-specific ESLint plugins (technology-specific addition)
- Technology uses Prettier (system) + custom Prettier config (technology-specific customization)
- Technology adds additional testing tools beyond Jest (technology-specific addition)

❌ **Not Allowed:**
- Technology removes Dependabot configuration (mandatory system component)
- Technology skips security scanning (mandatory system requirement)
- Technology removes pre-commit hooks (mandatory system component)

---

## 🤖 AI Assistant Instructions

**When setting up any technology, AI MUST:**

1. **FIRST**: Read this file (`system-policy.md`) to understand mandatory requirements
2. **SECOND**: Read `env_setup-instruction.md` to understand environment context
3. **THIRD**: Read technology-specific setup instruction file
4. **FOURTH**: Apply policies in priority order:
   - Ensure all system-wide mandatory components are included
   - Apply technology-specific configurations that don't conflict
   - Report any conflicts to user before proceeding

**During Setup:**
- Verify each mandatory component is included
- Check that technology-specific configs don't remove mandatory items
- If technology-specific config conflicts with system policy, system policy wins
- Inform user of any policy enforcement decisions

---

## 📁 File Structure Reference

```
.github/copilot-instructions/
├── env_setup-instruction.md      (Entry point - environment setup)
├── system-policy.md              (This file - system-wide policies)
└── [technology]-project-setup-instruction.md  (Technology-specific, when available)

[technology]/
├── [technology]-setup-instruction.md    (Technology-specific setup)
├── [technology]-configuration.md        (Technology-specific config)
├── [technology]-ai-instructions.md      (Technology-specific AI rules)
└── [technology]-setup-steps.md         (Technology-specific steps)
```

---

## 🔗 Related Files

- **[env_setup-instruction.md](./env_setup-instruction.md)** - Environment setup entry point
- **Technology-specific setup files** - Located in `[technology]/` folders

---

**Last Updated**: [AI: Add current date]  
**Maintained By**: Development Team  
**Applies To**: All technology setups in DevStarterKit

