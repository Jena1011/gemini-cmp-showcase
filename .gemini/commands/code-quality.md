---
description: Run code quality checks on a directory
allowed-tools: Read, Glob, Grep, Bash(./gradlew:*)
---

# Code Quality Review

Review code quality in: $ARGUMENTS

## Instructions

1. **Identify files to review**:
   - Find all `.kt` and `.kts` files in the directory
   - Exclude test files and generated files

2. **Run automated checks**:
   ```bash
   ./gradlew detekt
   ./gradlew compileKotlin
   ```

3. **Manual review checklist**:
   - [ ] No `!!` force unwrap (use `?.`, `?:`, or `requireNotNull`)
   - [ ] Prefer `val` over `var`
   - [ ] Proper error handling with try/catch or Result
   - [ ] UI states modeled with sealed class/interface
   - [ ] Empty states for lists
   - [ ] Buttons disabled during async operations
   - [ ] Coroutine scope usage is correct

4. **Report findings** organized by severity:
   - Critical (must fix)
   - Warning (should fix)
   - Suggestion (could improve)
