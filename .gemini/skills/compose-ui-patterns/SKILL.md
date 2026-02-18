---
name: compose-ui-patterns
description: Compose Multiplatform UI patterns for loading states, error handling, and data fetching. Use when building UI components, handling async data, or managing UI states with sealed classes.
---

# Compose UI Patterns

## Core Principles

1. **Never show stale UI** - Loading indicators only when actually loading
2. **Always surface errors** - Users must know when something fails
3. **Model state explicitly** - Use sealed class/interface for UI states
4. **Progressive disclosure** - Show content as it becomes available
5. **Graceful degradation** - Partial data is better than no data

## UI State Modeling

### The Sealed Class Pattern

**Always model screen state with a sealed class.**

```kotlin
sealed class UiState<out T> {
    data object Loading : UiState<Nothing>()
    data class Success<T>(val data: T) : UiState<T>()
    data class Error(val message: String, val cause: Throwable? = null) : UiState<Nothing>()
    data object Empty : UiState<Nothing>()
}
```

### Consuming UiState in Compose

```kotlin
// CORRECT - Exhaustive when expression handles all states
@Composable
fun ItemListScreen(viewModel: ItemListViewModel) {
    val uiState by viewModel.uiState.collectAsState()

    when (val state = uiState) {
        is UiState.Loading -> LoadingIndicator()
        is UiState.Error -> ErrorState(
            message = state.message,
            onRetry = { viewModel.refresh() }
        )
        is UiState.Empty -> EmptyState(
            title = "No items yet",
            description = "Create your first item"
        )
        is UiState.Success -> ItemList(items = state.data)
    }
}
```

### Loading State Decision Tree

```
Is there an error?
  -> Yes: Show error state with retry option
  -> No: Continue

Is it loading AND we have no data?
  -> Yes: Show loading indicator (CircularProgressIndicator / Skeleton)
  -> No: Continue

Do we have data?
  -> Yes, with items: Show the data
  -> Yes, but empty: Show empty state
  -> No: Show loading (fallback)
```

## Error Handling Patterns

### The Error Handling Hierarchy

```
1. Inline error (field-level) -> Form validation errors
2. Snackbar notification -> Recoverable errors, user can retry
3. Error banner -> Page-level errors, data still partially usable
4. Full error screen -> Unrecoverable, needs user action
```

### Always Show Errors

**CRITICAL: Never swallow errors silently.**

```kotlin
// CORRECT - Error surfaced to user via Snackbar
viewModelScope.launch {
    try {
        val result = repository.createItem(input)
        _uiState.value = UiState.Success(result)
        _snackbarMessage.emit("Item created")
    } catch (e: Exception) {
        logger.error("createItem failed", e)
        _snackbarMessage.emit("Failed to create item")
    }
}

// WRONG - Error silently caught
viewModelScope.launch {
    try {
        repository.createItem(input)
    } catch (e: Exception) {
        e.printStackTrace() // User sees nothing!
    }
}
```

### Error State Composable

```kotlin
@Composable
fun ErrorState(
    message: String,
    onRetry: (() -> Unit)? = null,
    title: String = "Something went wrong"
) {
    Column(
        modifier = Modifier.fillMaxSize().padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Icon(
            imageVector = Icons.Default.Warning,
            contentDescription = null,
            tint = MaterialTheme.colorScheme.error
        )
        Spacer(modifier = Modifier.height(8.dp))
        Text(text = title, style = MaterialTheme.typography.titleMedium)
        Spacer(modifier = Modifier.height(4.dp))
        Text(text = message, style = MaterialTheme.typography.bodyMedium)
        if (onRetry != null) {
            Spacer(modifier = Modifier.height(16.dp))
            Button(onClick = onRetry) { Text("Try Again") }
        }
    }
}
```

## Button State Patterns

### Disable During Operations

**CRITICAL: Always disable triggers during async operations.**

```kotlin
// CORRECT - Button disabled and shows loading
var isSubmitting by remember { mutableStateOf(false) }

Button(
    onClick = { /* handle submit */ },
    enabled = isFormValid && !isSubmitting
) {
    if (isSubmitting) {
        CircularProgressIndicator(
            modifier = Modifier.size(16.dp),
            strokeWidth = 2.dp
        )
        Spacer(modifier = Modifier.width(8.dp))
    }
    Text("Submit")
}

// WRONG - User can tap multiple times
Button(onClick = { submit() }) {
    Text(if (isSubmitting) "Submitting..." else "Submit")
}
```

## Empty States

### Every list/collection MUST have an empty state

```kotlin
// CORRECT - Explicit empty state
LazyColumn {
    if (items.isEmpty()) {
        item {
            EmptyState(
                icon = Icons.Default.Add,
                title = "No items yet",
                description = "Create your first item"
            )
        }
    } else {
        items(items) { item -> ItemRow(item) }
    }
}
```

## Side Effects

### LaunchedEffect for One-Time Operations

```kotlin
@Composable
fun ItemDetailScreen(itemId: String, viewModel: ItemDetailViewModel) {
    // Load data when itemId changes
    LaunchedEffect(itemId) {
        viewModel.loadItem(itemId)
    }

    val uiState by viewModel.uiState.collectAsState()
    // ... render based on state
}
```

### Snackbar with Side Effects

```kotlin
@Composable
fun ScreenWithSnackbar(viewModel: MyViewModel) {
    val snackbarHostState = remember { SnackbarHostState() }
    val message by viewModel.snackbarMessage.collectAsState(initial = null)

    LaunchedEffect(message) {
        message?.let {
            snackbarHostState.showSnackbar(it)
        }
    }

    Scaffold(snackbarHost = { SnackbarHost(snackbarHostState) }) {
        // content
    }
}
```

## Anti-Patterns

### Loading States

```kotlin
// WRONG - Shows spinner even when we have cached data
if (isLoading) LoadingIndicator()

// CORRECT - Only show loading without data
when (uiState) {
    is UiState.Loading -> LoadingIndicator()
    is UiState.Success -> Content(uiState.data)
    // ...
}
```

### Error Handling

```kotlin
// WRONG - Error swallowed
try { repository.save(data) } catch (e: Exception) { println(e) }

// CORRECT - Error surfaced
try {
    repository.save(data)
} catch (e: Exception) {
    logger.error("save failed", e)
    _snackbarMessage.emit("Save failed: ${e.message}")
}
```

## Checklist

Before completing any UI component:

**UI States:**
- [ ] Error state handled and shown to user
- [ ] Loading state shown only when no data exists
- [ ] Empty state provided for collections
- [ ] Buttons disabled during async operations
- [ ] Buttons show loading indicator when appropriate

**Data & Mutations:**
- [ ] All operations have error handling with user feedback
- [ ] State modeled with sealed class/interface

## Integration with Other Skills

- **ktor-networking**: Use response handling with proper error states
- **kotlin-testing**: Test all UI states (loading, error, empty, success)
- **compose-form-patterns**: Apply form submission patterns
