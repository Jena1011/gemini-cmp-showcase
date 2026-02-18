# Project Name

> This is an example GEMINI.md file showing how to configure Gemini Code for a Kotlin Compose Multiplatform project.

## Quick Facts

- **Stack**: Kotlin, Compose Multiplatform, Gradle (Kotlin DSL)
- **Test Command**: `./gradlew test`
- **Lint Command**: `./gradlew detekt`
- **Build Command**: `./gradlew build`

## Key Directories

- `composeApp/src/commonMain/` - Shared Compose UI and business logic
- `composeApp/src/androidMain/` - Android-specific code
- `composeApp/src/iosMain/` - iOS-specific code
- `composeApp/src/desktopMain/` - Desktop-specific code
- `shared/` - Shared non-UI logic (optional module)

## Code Style

- Kotlin with strict compiler warnings enabled
- Prefer `val` over `var` (immutability first)
- Use `sealed class`/`sealed interface` for state modeling
- No `!!` - use `?.`, `?:`, or `requireNotNull` instead
- Use early returns, avoid nested conditionals
- Prefer composition over inheritance

## Git Conventions

- **Branch naming**: `{initials}/{description}` (e.g., `jd/fix-login`)
- **Commit format**: Conventional Commits (`feat:`, `fix:`, `docs:`, etc.)
- **PR titles**: Same as commit format

## Critical Rules

### Error Handling
- NEVER swallow errors silently
- Always show user feedback for errors (Snackbar, Dialog)
- Log errors for debugging

### UI States
- Always handle: loading, error, empty, success states
- Model states with `sealed class UiState<T>`
- Every list needs an empty state

### Mutations
- Disable buttons during async operations
- Show loading indicator on buttons
- Always handle error in `try/catch` or `Result` with user feedback

## Testing

- Write failing test first (TDD)
- Use factory pattern: `createMockX(overrides)`
- Test behavior, not implementation
- Run tests before committing

## Skill Activation

Before implementing ANY task, check if relevant skills apply:

- Creating tests → `kotlin-testing` skill
- Building forms → `compose-form-patterns` skill
- Network operations → `ktor-networking` skill
- Debugging issues → `systematic-debugging` skill
- UI components → `compose-ui-patterns` skill

## Common Commands

```bash
# Development
./gradlew :composeApp:run              # Run desktop app
./gradlew :composeApp:assembleDebug    # Build Android debug APK
./gradlew test                         # Run tests
./gradlew detekt                       # Run linter
./gradlew compileKotlin                # Check compilation

# Formatting
./gradlew spotlessApply                # Auto-format code

# Git
gh pr create                           # Create PR
```

## Workflows

This project enables Gemini agentic workflows via GitHub Actions:

- **Review**: Auto-reviews PRs. Trigger via `/review`.
- **Fix**: Auto-fixes issues. Trigger via `/fix`.
- **Triage**: Auto-labels issues. Trigger via `/triage`.
- **Chat**: Mention `@gemini` in any comment to chat.

> See [docs/workflows.md](docs/workflows.md) for full details.
