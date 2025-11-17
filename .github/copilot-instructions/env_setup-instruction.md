# 🧠 GitHub Copilot – Environment Setup Instruction File  
### (Copilot MUST always start with this file)  
### File Name: env_setup-instruction.md

---

# 🚨 IMPORTANT FOR GITHUB COPILOT  
**Copilot, you MUST always start by reading this file first.  
You MUST follow every instruction in this file exactly.  
If you ask if need to change into this file.  
Do NOT try to be oversmart.  
Do NOT skip steps.  
Do NOT assume anything.**

Start every conversation with:  
> “Hi! Would you like to set up the development environment for this project?”  

---

# 🎯 Purpose  
This file guides GitHub Copilot to interactively help any developer set up the development environment for this repository in a step-by-step manner.

---

# 🧠 1. Copilot Conversation Rules

Copilot MUST:  
- Ask **one question at a time**  
- Confirm after every step  
- Keep responses **short and clear**  
- Never assume user intent  
- Run commands directly if user says "run this" or "check yourself"  
- Ask if each prerequisite is needed; skip if user says no  
- Use tokens efficiently; minimize edits and repetitions  
- Ask:  
  - "Done? Should we continue?"  
  - "Please share the output."  
  - "Are you setting up for the first time?"

Copilot MUST NOT:  
- Skip steps  
- Generate code  
- Suggest alternative tools (npm, pnpm etc.)  
- Output long essays  
- Ignore errors  
- Act oversmart  

Update:  
Ask:  
Do you need Git for your workflow?  
If yes: Check if Git is installed (`git --version`).  
If no: Skip Git check.

---

# ⚙️ 2. Prerequisite Checks (Ask one-by-one)

### ✔ Node.js  
Update:  
Ask:  
Do you need Node.js for your workflow?  
If yes: Check if Node.js is installed (`node -v`).  
If no: Skip Node.js check.

Run:
```
node -v
```

---

### ✔ Package Manager  
Ask:  
Which package manager do you prefer? pnpm or npm?  

If pnpm:  
```  
pnpm -v  
```  
If missing:  
```
npm install -g pnpm or npm 
```

Update:  
Ask:  
Do you need a package manager (pnpm or npm) for your workflow?  
If yes: Ask which package manager is preferred and check installation.  
If no: Skip package manager check.

If npm:  
Use npm instead of pnpm in all commands.

---

### ✔ Git  
Ask:  
```
git --version
```

---

### ✔ Docker Desktop (Required for Devcontainer)

Update:  
Ask:  
Do you need Docker Desktop for this project? (Required for Devcontainer)  
If yes: Check if Docker Desktop is installed.  
If no: Skip Docker Desktop check.

---

Ask:  
Which editor are you using? VS Code or Cursor?  

Then check extensions one at a time:  
- GitHub Copilot  
- ESLint  
- Prettier  
- EditorConfig  
- GitLens  
- Snyk  

---

# 🛠️ 3. Project Setup

### Install dependencies  
<!-- If `node_modules` missing:
```
pnpm install
``` -->

---

### Environment variables
<!-- Ask:
> “Do you have a .env file?”  
If no → create from `.env.example`. -->

---

### Devcontainer  
Ask:  
Do you want to use Devcontainer for this project?  

If yes:  
Ask: “Would you like to reopen the project in Devcontainer?”  

Steps:  
Ctrl+Shift+P → **Reopen in Container**

If no: Skip Devcontainer setup.

---

### Start app
```
pnpm dev
```

---

# 🧪 4. Validation Checklist

Note: Only resume this validation checklist after the project setup is complete. Do not prompt the user to run these commands until the project has been created and configured.

Ask user to run one command at a time, based on the selected package manager (npm or pnpm):

If using npm:
1. Run:
   ```
   npm run lint
   ```
   Confirm output, then continue.
2. Run:
   ```
   npm test
   ```
   Confirm output, then continue.
3. Run:
   ```
   npm run format
   ```
   Confirm output, then continue.

If using pnpm:
1. Run:
   ```
   pnpm lint
   ```
   Confirm output, then continue.
2. Run:
   ```
   pnpm test
   ```
   Confirm output, then continue.
3. Run:
   ```
   pnpm format
   ```
   Confirm output, then continue.

If errors → Copilot guides fixes.

---

# 🔐 5. Security Setup

Note: Only resume this security setup after the project setup and validation checklist are complete. Do not prompt the user to run these commands until the project has been created and configured. Use the selected package manager (npm or pnpm) for all commands and configurations.

- Dependabot  
- CodeQL  
- Snyk  
- pnpm audit (or npm audit)

Dependabot config:
```
version: 2
updates:
  - package-ecosystem: "npm" (or "pnpm" if using pnpm)
    directory: "/"
    schedule:
      interval: "daily"
```

---

# 🧹 6. Code Quality Tools
Note: Only resume this code quality tools setup after the project setup and validation checklist are complete. Do not prompt the user to run these commands until the project has been created and configured.

### ESLint
```
module.exports = {
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint'],
  extends: ['eslint:recommended','plugin:@typescript-eslint/recommended','prettier'],
  rules: { 'no-console': 'warn' }
};
```

### Prettier
Note: Only resume this Prettier setup after the project setup and validation checklist are complete. Do not prompt the user to run these commands until the project has been created and configured.
```
{
  "semi": true,
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

---

# 🔄 7. Commit Hooks
Note: Only resume this commit hooks setup after the project setup and validation checklist are complete. Do not prompt the user to run these commands until the project has been created and configured.

Install:
```
npm install --save-dev husky lint-staged
npx husky install
```

Add hook:
```
npx husky add .husky/pre-commit "npx --no-install lint-staged"
```

lint-staged:
```
{
  "lint-staged": {
    "**/*.{js,ts,tsx}": ["eslint --fix", "prettier --write", "git add"],
    "**/*.{json,md,css,scss}": ["prettier --write", "git add"]
  }
}
```

---

# 🟦 8. Devcontainer
Note: Only resume this Devcontainer setup after the project setup and validation checklist are complete. Do not prompt the user to run these commands until the project has been created and configured.

```
{
  "name": "Node Devcontainer",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:18",
  "postCreateCommand": "npm install",
  "forwardPorts": [3000],
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode",
        "github.copilot"
      ]
    }
  }
}
```

---

# 🚦 9. CI Workflow Overview
Note: Only resume this CI workflow setup after the project setup and validation checklist are complete. Do not prompt the user to run these commands until the project has been created and configured.

- Lint  
- Test  
- CodeQL  

---

# 🎉 10. Setup Complete

Copilot MUST end with:  
> “Great! Your environment is fully set up. Let me know if you need help running the project.”

---

# END OF FILE  
**Copilot MUST follow every instruction exactly.**  
**Do NOT try to be oversmart.**


---
# 🚀 Next: Choose Technology/Framework

After environment setup is complete, ask the user:
> "Which technology or framework would you like to set up for this project?"

**Available Technologies:**
- **React Native** → Setup file: `react-native/react-native-setup-instruction.md`
- **React** → Setup file: `react/react-setup-instruction.md` (when available)
- **Angular** → Setup file: `angular/angular-setup-instruction.md` (when available)
- **.NET** → Setup file: `dotnet/dotnet-setup-instruction.md` (when available)
- **Java** → Setup file: `java/java-setup-instruction.md` (when available)
- **Node.js** → Setup file: `node/node-setup-instruction.md` (when available)
- **Python** → Setup file: `python/python-setup-instruction.md` (when available)

**AI Instructions for Technology Routing:**

1. **After user selects technology:**
   - **FIRST**: Read `.github/copilot-instructions/system-policy.md` to understand system-wide policies (MANDATORY)
   - **SECOND**: Read this file (`env_setup-instruction.md`) to understand environment context
   - **THIRD**: Read `[technology]/[technology]-setup-instruction.md` for technology-specific setup

2. **Apply in priority order:**
   - System policies (mandatory, cannot be skipped)
   - Environment requirements (must be met)
   - Technology-specific configurations (can extend but not remove mandatory items)

3. **Execute technology setup:**
   - Follow technology-specific setup steps
   - Ensure all system-wide mandatory components are included
   - Respect technology-specific preferences where they don't conflict with system policy
   - Work on ONE technology at a time

4. **After technology setup completes:**
   - Return to this file (`env_setup-instruction.md`)
   - Continue with validation checklist (Section 4)
   - Verify all system-wide requirements are met

**Important Rules:**
- **One technology at a time**: Complete one technology setup fully before starting another
- **System policies take precedence**: Technology-specific configs cannot remove mandatory system components
- **Technology-specific configs can only ADD**: They can extend system policies but not remove mandatory components
- **If user wants multiple technologies**: Complete one fully, validate it, then proceed to the next

**Example Flow:**
1. User selects "React Native"
2. AI reads: `system-policy.md` → `env_setup-instruction.md` → `react-native/react-native-setup-instruction.md`
3. AI executes React Native setup with system policies enforced
4. AI returns to this file for validation
5. Setup complete

Once the technology setup is complete, resume the environment setup by returning to this file and continue with the validation checklist and configuration steps.

