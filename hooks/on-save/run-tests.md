# Run Tests Hook

## Trigger
On-save — runs when a source file is saved

## Behavior
1. Determine the test file associated with the saved file:
   - `src/foo.ts` → `tests/foo.test.ts` or `src/foo.spec.ts`
   - `src/utils/bar.py` → `tests/test_bar.py`
2. If a matching test exists, run it
3. Display results inline:
   - ✅ All tests pass
   - ❌ Failed tests with details
4. If no matching test, skip silently

## Configuration
- Test runner auto-detected from `package.json`, `pyproject.toml`, etc.
- Timeout: 30 seconds per test run
