# Gemini Code Skills

This directory contains project-specific skills that provide Gemini with domain knowledge and best practices for a Kotlin Compose Multiplatform codebase.

## Skills by Category

### Code Quality & Patterns
| Skill | Description |
|-------|-------------|
| [kotlin-testing](./kotlin-testing/SKILL.md) | kotlin.test, MockK, factory functions, Compose UI testing, TDD workflow |
| [systematic-debugging](./systematic-debugging/SKILL.md) | Four-phase debugging methodology, root cause analysis |

### Compose & UI
| Skill | Description |
|-------|-------------|
| [compose-ui-patterns](./compose-ui-patterns/SKILL.md) | Compose patterns, sealed class UiState, loading/error/empty states, LaunchedEffect |
| [compose-design-system](./compose-design-system/SKILL.md) | Material3 theming, MaterialTheme tokens, Column/Row/Box/Surface, Modifier patterns |
| [compose-form-patterns](./compose-form-patterns/SKILL.md) | Form handling with TextField, validation, submission with coroutines |

### Data & API
| Skill | Description |
|-------|-------------|
| [ktor-networking](./ktor-networking/SKILL.md) | Ktor HttpClient setup, Content Negotiation, Repository pattern, error handling |

## Skill Combinations for Common Tasks

### Building a New Feature
1. **compose-ui-patterns** - Loading/error/empty states with sealed class
2. **ktor-networking** - Create API calls with Repository pattern
3. **compose-design-system** - UI implementation with Material3
4. **kotlin-testing** - Write tests (TDD)

### Building a Form
1. **compose-form-patterns** - Form structure and validation
2. **ktor-networking** - API submission via repository
3. **compose-ui-patterns** - Loading/error handling

### Debugging an Issue
1. **systematic-debugging** - Root cause analysis
2. **kotlin-testing** - Write failing test first

## How Skills Work

Skills are automatically invoked when Gemini recognizes relevant context. Each skill provides:

- **When to Use** - Trigger conditions
- **Core Patterns** - Best practices and examples
- **Anti-Patterns** - What to avoid
- **Integration** - How skills connect

## Adding New Skills

1. Create directory: `.gemini/skills/skill-name/`
2. Add `SKILL.md` (case-sensitive) with YAML frontmatter:
   ```yaml
   ---
   # Required fields
   name: skill-name              # Lowercase, hyphens, max 64 chars
   description: What it does and when to use it. Include trigger keywords.  # Max 1024 chars

   # Optional fields
   allowed-tools: Read, Grep, Glob    # Restrict available tools
   model: gemini-sonnet-4-20250514    # Specific model to use
   ---
   ```
3. Include standard sections: When to Use, Core Patterns, Anti-Patterns, Integration
4. Add to this README
5. Add triggers to `.gemini/hooks/skill-rules.json`

**Important:** The `description` field is critical—Gemini uses semantic matching on it to decide when to apply the skill. Include keywords users would naturally mention.

## Maintenance

- Update skills when patterns change
- Remove outdated information
- Add new patterns as they emerge
- Keep examples current with codebase
