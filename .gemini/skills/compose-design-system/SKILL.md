---
name: compose-design-system
description: Material3 design system and Compose component patterns. Use when building UI, using Material theme tokens, or working with Column/Row/Box/Surface and Modifier patterns.
---

# Compose Design System

## Design System Overview

Use Material3 components and theme tokens instead of hard-coded values. This ensures consistent styling and behavior across platforms.

## Material Theme Tokens

**NEVER hard-code values. Always use MaterialTheme tokens.**

### Color Tokens

```kotlin
// CORRECT - Semantic Material3 tokens
Text(color = MaterialTheme.colorScheme.onSurface)
Surface(color = MaterialTheme.colorScheme.surface)

// WRONG - Hard-coded colors
Text(color = Color(0xFF333333))
Surface(color = Color.White)
```

| Semantic Token | Use For |
|----------------|---------|
| `primary` | Brand/accent color |
| `onPrimary` | Text/icons on primary |
| `surface` | Background surfaces |
| `onSurface` | Main text on surface |
| `onSurfaceVariant` | Supporting text |
| `error` | Error states |
| `onError` | Text/icons on error |
| `outline` | Borders, dividers |

### Typography Tokens

```kotlin
// CORRECT - Material typography
Text(style = MaterialTheme.typography.headlineMedium)
Text(style = MaterialTheme.typography.bodyLarge)

// WRONG - Hard-coded text style
Text(fontSize = 24.sp, fontWeight = FontWeight.Bold)
```

| Token | Use For |
|-------|---------|
| `displayLarge/Medium/Small` | Hero text |
| `headlineLarge/Medium/Small` | Section headers |
| `titleLarge/Medium/Small` | Card/dialog titles |
| `bodyLarge/Medium/Small` | Body content |
| `labelLarge/Medium/Small` | Buttons, tabs |

### Shape Tokens

```kotlin
// CORRECT - Material shapes
Surface(shape = MaterialTheme.shapes.medium)

// WRONG - Hard-coded shape
Surface(shape = RoundedCornerShape(8.dp))
```

## Core Layout Components

### Column (Vertical)

```kotlin
Column(
    modifier = Modifier.fillMaxWidth().padding(16.dp),
    verticalArrangement = Arrangement.spacedBy(8.dp)
) {
    Text("Title", style = MaterialTheme.typography.headlineSmall)
    Text("Content", style = MaterialTheme.typography.bodyMedium)
}
```

### Row (Horizontal)

```kotlin
Row(
    modifier = Modifier.fillMaxWidth().padding(16.dp),
    horizontalArrangement = Arrangement.spacedBy(12.dp),
    verticalAlignment = Alignment.CenterVertically
) {
    Icon(Icons.Default.Person, contentDescription = null)
    Text("Username")
}
```

### Box (Layered)

```kotlin
Box(
    modifier = Modifier.fillMaxSize(),
    contentAlignment = Alignment.Center
) {
    CircularProgressIndicator()
}
```

### Surface

```kotlin
Surface(
    modifier = Modifier.fillMaxWidth(),
    shape = MaterialTheme.shapes.medium,
    tonalElevation = 2.dp
) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text("Card Title", style = MaterialTheme.typography.titleMedium)
        Text("Card content", style = MaterialTheme.typography.bodyMedium)
    }
}
```

## Modifier Patterns

### Ordering Matters

```kotlin
// CORRECT - padding inside the background
Modifier
    .fillMaxWidth()
    .background(MaterialTheme.colorScheme.surface)
    .padding(16.dp) // Padding applied after background

// DIFFERENT - padding outside the background (margin-like)
Modifier
    .fillMaxWidth()
    .padding(16.dp) // Acts like margin
    .background(MaterialTheme.colorScheme.surface)
```

### Common Modifier Chains

```kotlin
// Clickable card
Modifier
    .fillMaxWidth()
    .clip(MaterialTheme.shapes.medium)
    .clickable { onClick() }
    .padding(16.dp)

// Scrollable content
Modifier
    .fillMaxSize()
    .verticalScroll(rememberScrollState())
    .padding(16.dp)
```

## Material3 Components

### Button Variants

```kotlin
// Primary action
Button(onClick = { }) { Text("Primary") }

// Secondary action
OutlinedButton(onClick = { }) { Text("Secondary") }

// Tertiary/subtle action
TextButton(onClick = { }) { Text("Tertiary") }

// Floating action button
FloatingActionButton(onClick = { }) {
    Icon(Icons.Default.Add, contentDescription = "Add")
}
```

### TextField

```kotlin
OutlinedTextField(
    value = value,
    onValueChange = { onValueChange(it) },
    label = { Text("Field Name") },
    placeholder = { Text("Enter text") },
    isError = error != null,
    supportingText = error?.let { { Text(it) } },
    singleLine = true,
    modifier = Modifier.fillMaxWidth()
)
```

### Card

```kotlin
Card(
    modifier = Modifier.fillMaxWidth(),
    shape = MaterialTheme.shapes.medium
) {
    Column(modifier = Modifier.padding(16.dp)) {
        Text("Card Title", style = MaterialTheme.typography.titleMedium)
        Spacer(modifier = Modifier.height(8.dp))
        Text("Card content", style = MaterialTheme.typography.bodyMedium)
    }
}
```

## Screen Layout Pattern

```kotlin
@Composable
fun MyScreen(viewModel: MyViewModel) {
    Scaffold(
        topBar = {
            TopAppBar(title = { Text("Page Title") })
        },
        floatingActionButton = {
            FloatingActionButton(onClick = { /* action */ }) {
                Icon(Icons.Default.Add, contentDescription = "Add")
            }
        }
    ) { paddingValues ->
        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
                .padding(horizontal = 16.dp)
        ) {
            // Content
        }
    }
}
```

## List Item Layout

```kotlin
@Composable
fun ItemRow(item: Item, onClick: () -> Unit) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .clickable { onClick() }
            .padding(16.dp),
        horizontalArrangement = Arrangement.spacedBy(12.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        // Leading icon/avatar
        Surface(
            shape = CircleShape,
            color = MaterialTheme.colorScheme.primaryContainer,
            modifier = Modifier.size(40.dp)
        ) {
            Box(contentAlignment = Alignment.Center) {
                Text(item.name.first().toString())
            }
        }
        // Content
        Column(modifier = Modifier.weight(1f)) {
            Text(item.name, style = MaterialTheme.typography.bodyLarge)
            Text(
                item.description ?: "",
                style = MaterialTheme.typography.bodyMedium,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
        }
        // Trailing
        Icon(
            Icons.Default.ChevronRight,
            contentDescription = null,
            tint = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}
```

## Anti-Patterns

```kotlin
// WRONG - Hard-coded values
Text(color = Color.Black, fontSize = 18.sp, fontWeight = FontWeight.SemiBold)

// CORRECT - Material tokens
Text(
    color = MaterialTheme.colorScheme.onSurface,
    style = MaterialTheme.typography.titleMedium
)


// WRONG - Using basic composables without Material
Box(modifier = Modifier.background(Color.White).padding(16.dp))

// CORRECT - Using Surface for elevation and theming
Surface(tonalElevation = 2.dp) {
    Box(modifier = Modifier.padding(16.dp))
}
```

## Integration with Other Skills

- **compose-ui-patterns**: Use design system for UI state components
- **kotlin-testing**: Test composables with Material theme wrapper
- **compose-form-patterns**: Use Material TextField and Button
