# Kiro Hooks Library 🪝

<p align="center">
  <img src="https://img.shields.io/badge/Kiro-Hooks%20Library-00c896?style=for-the-badge" alt="Kiro Hooks">
  <img src="https://img.shields.io/badge/TEGNA-Kiro%20Developers-0f3460?style=for-the-badge" alt="TEGNA">
</p>

Reusable **agent hooks** for the Kiro IDE at TEGNA. Hooks are automated actions that trigger on file changes, commits, or specific events.

## 📁 Structure

```
hooks/
├── pre-commit/
│   ├── lint-check.md         # Run linter before commit
│   ├── format-code.md        # Auto-format changed files
│   └── secret-scan.md        # Scan for leaked secrets
├── on-save/
│   ├── run-tests.md          # Run relevant tests on save
│   └── type-check.md         # TypeScript type checking
├── on-create/
│   ├── add-header.md         # Add file header/copyright
│   └── scaffold-test.md      # Create matching test file
└── on-pr/
    ├── review-checklist.md   # Auto-generate PR checklist
    └── update-docs.md        # Flag if docs need updating
```

## 🚀 Usage

1. Copy desired hooks into your project's `.kiro/hooks/` directory
2. Kiro will automatically detect and run them at the appropriate trigger points
3. Customize the hook behavior by editing the markdown instructions

## 🪝 Available Hooks

| Hook | Trigger | Description |
|------|---------|-------------|
| `lint-check` | Pre-commit | Runs project linter on staged files |
| `format-code` | Pre-commit | Auto-formats code per conventions.md |
| `secret-scan` | Pre-commit | Checks for hardcoded secrets/keys |
| `run-tests` | On-save | Runs tests related to changed file |
| `type-check` | On-save | TypeScript/type validation |
| `add-header` | On-create | Adds standard file header |
| `scaffold-test` | On-create | Creates matching test file |
| `review-checklist` | On-PR | Generates review checklist |
| `update-docs` | On-PR | Flags documentation gaps |

## 🤝 Contributing

PRs welcome! Add your hooks and share with the team.

- Teams: **Kiro Developers** → #Information Sharing
- AD Group: **TGNA.AWS.Kiro.Pro**
