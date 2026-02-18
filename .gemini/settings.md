# Gemini Code Settings Documentation

## Environment Variables

- `INSIDE_CLAUDE_CODE`: "1" - Indicates code is running inside Gemini Code
- `BASH_DEFAULT_TIMEOUT_MS`: Default timeout for bash commands (7 minutes)
- `BASH_MAX_TIMEOUT_MS`: Maximum timeout for bash commands

## Hooks

### UserPromptSubmit

- **Skill Evaluation**: Analyzes prompts and suggests relevant skills
  - **Script**: `.gemini/hooks/skill-eval.sh`
  - **Behavior**: Matches keywords, file paths, and patterns to suggest skills

### PreToolUse

- **Main Branch Protection**: Prevents edits on main branch (5s timeout)
  - **Triggers**: Before editing files with Edit, MultiEdit, or Write tools
  - **Behavior**: Blocks file edits when on main branch, suggests creating feature branch

### PostToolUse

1. **Code Formatting**: Auto-format Kotlin files (60s timeout)
   - **Triggers**: After editing `.kt`, `.kts` files
   - **Command**: `./gradlew spotlessApply`
   - **Behavior**: Formats code, shows feedback if errors found

2. **Gradle Sync**: Auto-sync after build file changes (120s timeout)
   - **Triggers**: After editing `build.gradle.kts` or `libs.versions.toml` files
   - **Command**: `./gradlew --refresh-dependencies`
   - **Behavior**: Syncs dependencies, fails edit if sync fails

3. **Test Runner**: Run tests after test file changes (120s timeout)
   - **Triggers**: After editing `*Test.kt` files
   - **Command**: `./gradlew test`
   - **Behavior**: Runs tests, shows results, non-blocking

4. **Kotlin Compile Check**: Compile-check Kotlin files (60s timeout)
   - **Triggers**: After editing `.kt`, `.kts` files
   - **Command**: `./gradlew compileKotlin`
   - **Behavior**: Shows first errors only, non-blocking

## Hook Response Format

```json
{
  "feedback": "Message to show",
  "suppressOutput": true,
  "block": true,
  "continue": false
}
```

## Environment Variables in Hooks

- `$CLAUDE_TOOL_INPUT_FILE_PATH`: File being edited
- `$CLAUDE_TOOL_NAME`: Tool being used
- `$CLAUDE_PROJECT_DIR`: Project root directory

## Exit Codes

- `0`: Success
- `1`: Non-blocking error (shows feedback)
- `2`: Blocking error (PreToolUse only - blocks the action)
