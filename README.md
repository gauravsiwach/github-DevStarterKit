# ⚠️ **Setup First!**
Please read and follow [`env_setup-instruction.md`](./env_setup-instruction.md) before starting any development or installation steps.

# 🚀 DevStarterKit  
### AI-Powered Development Environment Setup Kit  
Standardized. Automated. Copilot-Driven.

DevStarterKit is a developer-focused starter kit designed to let GitHub Copilot interactively guide developers through the complete environment setup.  
It ensures consistent tooling, frictionless onboarding, and a modern AI-assisted workflow for development teams.

---

# ⭐ What This Project Does

### ✔ AI-guided environment setup using GitHub Copilot  
Guides developers step-by-step through prerequisites, installation, and configuration.

### ✔ Standardized tooling across all contributors  
Includes TypeScript, pnpm, ESLint, Prettier, Husky, lint-staged, and recommended VS Code settings.

### ✔ Devcontainer-based reproducible environments  
Ensures every developer — local or remote — has the exact same setup.

### ✔ Built-in CI for code quality and security  
GitHub Actions pipeline for linting, testing, and CodeQL security scanning.

### ✔ Security-first workflow  
Dependabot, pnpm audit, and Snyk-ready structure.

### ✔ Perfect for onboarding developers  
Especially helpful for teams adopting GitHub Copilot or Cursor.

---

# 📘 Important File: `env_setup-instruction.md`

GitHub Copilot uses this file as the **starting point** to guide developers through:

- Environment verification  
- Package installation  
- Devcontainer setup  
- Running the project  
- Linting, testing, and formatting validation  

Copilot always starts with:  
> “Hi! Would you like to set up the development environment for this project?”

---

# 📁 Folder Structure

```
/
├── README.md
├── env_setup-instruction.md       # Copilot starts here
├── .vscode/
│   └── settings.json
├── .devcontainer/
│   └── devcontainer.json
├── .editorconfig
├── package.json
├── tsconfig.json
├── .husky/
│   └── pre-commit
├── .github/
│   └── workflows/
│       └── ci.yml
```

---

# ⚙️ Tech Stack & Tooling

- Node.js  
- pnpm  
- TypeScript  
- ESLint + Prettier  
- Husky + lint-staged  
- Devcontainers  
- GitHub Actions  
- CodeQL Security Analysis  
- Dependabot  
- GitHub Copilot & Cursor Support

---

# 🧪 Commands

### Install dependencies
```
pnpm install
```

### Start development
```
pnpm dev
```

### Lint
```
pnpm lint
```

### Format
```
pnpm format
```

### Test
```
pnpm test
```

---

# 🙌 Who Is This For?

- Teams using GitHub Copilot or Cursor  
- Developers who want consistent setup  
- Projects requiring standardized onboarding  
- AI-driven development workflows  
- Organizations creating internal starter kits

---

# 🚀 Build Smarter, Not Harder

DevStarterKit helps you adopt an AI-first workflow with consistent tools, reproducible environments, and automated onboarding.

Start building with confidence and speed! 🚀
