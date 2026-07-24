# Lint Check Hook

## Trigger
Pre-commit — runs before each commit

## Behavior
1. Identify all staged files
2. Run the project's configured linter (ESLint, Pylint, etc.)
3. If errors found:
   - Display the errors clearly
   - Suggest fixes
   - Block commit until resolved
4. Warnings are displayed but don't block

## Configuration
- Respects `.eslintrc`, `pyproject.toml`, or project linter config
- Skips generated files and `node_modules/`
