# React Native Developer Ecosystem Setup

> **AI-assisted setup guide** for configuring React Native development environments with ESLint, Prettier, TypeScript, Jest, Git hooks, CI/CD, and more.

## 🚀 Quick Start

### Step 1: Add Files to Your Project

Copy the `react-native/` folder to your React Native project root.

### Step 2: Configure Your Setup

1. **Open `react-native/react-native-configuration.md`**
2. **Set `project_type`** (line ~24):
   - `"new"` - Brand new project
   - `"existing"` - Project with existing configs
   - `"auto-detect"` - Auto-detect (recommended)
3. **Enable/disable tools** as needed (lines ~67-72):
   - `enable_eslint`, `enable_prettier`, `enable_typescript`, `enable_jest`, etc.
4. **Choose VS Code extensions** (lines ~75-84)

### Step 3: Run Setup with AI

Use this prompt in Cursor IDE or GitHub Copilot Chat:

```
@react-native/react-native-setup-instruction.md

Please set up the React Native development ecosystem for this project.

Project type: auto-detect
```

---

## 🔍 How to Check and Modify Configuration

### Check Current Configuration

Open `react-native/react-native-configuration.md` and look for:
- **Line ~24**: `project_type` setting
- **Lines ~67-72**: Tool enable/disable flags
- **Lines ~75-84**: VS Code extension flags
- **Lines ~54-64**: Automation settings

### Modify Configuration

1. **Open `react-native-configuration.md`**
2. **Change values**:
   - Set `project_type` to `"new"`, `"existing"`, or `"auto-detect"`
   - Set `enable_*` flags to `true`/`false` to include/exclude tools
   - Set `extensions.*` flags to `true`/`false` for VS Code extensions
3. **Save the file**
4. **Re-run AI setup** with the same prompt

### Advanced Configuration

For detailed customization, see the "Advanced Configuration" section in `react-native-configuration.md` or create `.react-native-ecosystem.config.yaml` in your project root.

---

## 💬 AI Chat Prompt Examples

### Basic Setup
```
@react-native/react-native-setup-instruction.md

Please set up the React Native development ecosystem for this project.
Project type: auto-detect
```

### Customized Setup
```
@react-native/react-native-setup-instruction.md

Please set up the React Native development ecosystem for this project.

Requirements:
- Project type: existing
- Enable: ESLint, Prettier, TypeScript, Jest
- Disable: Husky
- Setup mode: step_by_step

Please check existing configurations and merge intelligently.
```

### New Project - Full Setup
```
@react-native/react-native-setup-instruction.md

Set up a complete React Native development environment for this new project.
Project type: new
Setup mode: auto
Enable all recommended tools.
```

---

## ✅ Verify Setup

After setup completes, run:

```bash
npm run lint          # Check linting
npm run format:check  # Check formatting
npm run typecheck     # Type check (if TypeScript)
npm test              # Run tests (if Jest)
```

---

## 🆘 Quick Troubleshooting

**AI didn't read all files?**  
→ Make sure you use `@react-native/react-native-setup-instruction.md` format

**Configuration not applied?**  
→ Check `project_type` is set correctly in `react-native-configuration.md`

**Existing configs being overwritten?**  
→ Set `project_type: "existing"` and `setup_mode: "step_by_step"`

**Wrong tools installed?**  
→ Check `enable_*` flags in `react-native-configuration.md` and set unwanted ones to `false`

---

## 📚 For More Details

- **`react-native-configuration.md`** - All configuration options and customization
- **`react-native-setup-steps.md`** - Detailed step-by-step instructions
- **`react-native-ai-instructions.md`** - How AI processes the setup
- **`react-native-setup-instruction.md`** - Main file (reference in AI chat)

---

**Last Updated**: [Add current date]  
**Maintained By**: Development Team
