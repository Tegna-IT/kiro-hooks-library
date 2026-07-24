# Secret Scan Hook

## Trigger
Pre-commit — runs before each commit

## Behavior
1. Scan staged files for potential secrets:
   - API keys (patterns: `AKIA...`, `sk-...`, etc.)
   - Connection strings
   - Passwords in plaintext
   - Private keys (RSA, SSH)
   - AWS credentials
   - Azure/GCP tokens
2. If secrets found:
   - **BLOCK** the commit
   - Show file and line number
   - Suggest using environment variables or Secrets Manager
3. Ignore patterns in `.kiro/hooks/secret-scan-ignore`

## False Positive Handling
Add patterns to `.kiro/hooks/secret-scan-ignore` (one per line)
