---
name: kotlin-testing
description: Kotlin testing patterns with kotlin.test, MockK, factory functions, and TDD workflow. Use when writing unit tests, creating test factories, testing Compose UI, or following TDD red-green-refactor cycle.
---

# Kotlin Testing Patterns

## Testing Philosophy

**Test-Driven Development (TDD):**
- Write failing test FIRST
- Implement minimal code to pass
- Refactor after green
- Never write production code without a failing test

**Behavior-Driven Testing:**
- Test behavior, not implementation
- Focus on public APIs and business requirements
- Avoid testing implementation details
- Use descriptive test names that describe behavior

**Factory Pattern:**
- Create `createMockX(overrides)` functions
- Provide sensible defaults
- Allow overriding specific properties
- Keep tests DRY and maintainable

## Test Framework Setup

### kotlin.test (Multiplatform)

```kotlin
// commonTest
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertNotNull
import kotlin.test.assertNull
import kotlin.test.assertTrue
import kotlin.test.assertFalse
import kotlin.test.assertFailsWith
```

### MockK (JVM/Android)

```kotlin
import io.mockk.coEvery
import io.mockk.coVerify
import io.mockk.mockk
import io.mockk.slot
```

## Factory Pattern

### Data Factory

```kotlin
fun createMockUser(
    id: String = "123",
    name: String = "John Doe",
    email: String = "john@example.com",
    role: UserRole = UserRole.USER
): User = User(
    id = id,
    name = name,
    email = email,
    role = role
)

// Usage
@Test
fun `should display admin badge for admin users`() {
    val user = createMockUser(role = UserRole.ADMIN)
    // ... test with user
}
```

### Item Factory

```kotlin
fun createMockItem(
    id: String = "item-1",
    name: String = "Test Item",
    description: String? = "A test item",
    createdAt: String = "2024-01-01T00:00:00Z"
): Item = Item(
    id = id,
    name = name,
    description = description,
    createdAt = createdAt
)

fun createMockItemList(count: Int = 3): List<Item> =
    (1..count).map { createMockItem(id = "item-$it", name = "Item $it") }
```

## ViewModel Testing

### Testing with MockK and Coroutines

```kotlin
class ItemListViewModelTest {

    private val repository = mockk<ItemRepository>()
    private lateinit var viewModel: ItemListViewModel

    @Test
    fun `should load items on init`() = runTest {
        // Arrange
        val items = createMockItemList(3)
        coEvery { repository.getItems() } returns items

        // Act
        viewModel = ItemListViewModel(repository)
        advanceUntilIdle()

        // Assert
        val state = viewModel.uiState.value
        assertTrue(state is UiState.Success)
        assertEquals(3, (state as UiState.Success).data.size)
    }

    @Test
    fun `should show error when loading fails`() = runTest {
        // Arrange
        coEvery { repository.getItems() } throws RuntimeException("Network error")

        // Act
        viewModel = ItemListViewModel(repository)
        advanceUntilIdle()

        // Assert
        val state = viewModel.uiState.value
        assertTrue(state is UiState.Error)
        assertEquals("Network error", (state as UiState.Error).message)
    }

    @Test
    fun `should show empty state when no items`() = runTest {
        // Arrange
        coEvery { repository.getItems() } returns emptyList()

        // Act
        viewModel = ItemListViewModel(repository)
        advanceUntilIdle()

        // Assert
        assertTrue(viewModel.uiState.value is UiState.Empty)
    }
}
```

## Repository Testing

```kotlin
class ItemRepositoryImplTest {

    private val mockEngine = MockEngine { request ->
        when (request.url.encodedPath) {
            "/items" -> respond(
                content = Json.encodeToString(
                    ApiResponse(data = createMockItemList(2))
                ),
                headers = headersOf("Content-Type" to listOf("application/json"))
            )
            else -> respondError(HttpStatusCode.NotFound)
        }
    }

    private val client = HttpClient(mockEngine) {
        install(ContentNegotiation) { json() }
    }

    private val repository = ItemRepositoryImpl(client)

    @Test
    fun `should return items from API`() = runTest {
        val items = repository.getItems()
        assertEquals(2, items.size)
        assertEquals("Item 1", items[0].name)
    }
}
```

## Validation Testing

```kotlin
class ValidationTest {

    @Test
    fun `validateEmail returns null for valid email`() {
        assertNull(validateEmail("user@example.com"))
    }

    @Test
    fun `validateEmail returns error for empty email`() {
        assertEquals("Email is required", validateEmail(""))
    }

    @Test
    fun `validateEmail returns error for invalid format`() {
        assertEquals("Invalid email address", validateEmail("not-an-email"))
    }

    @Test
    fun `validatePassword returns null for strong password`() {
        assertNull(validatePassword("StrongP4ss"))
    }

    @Test
    fun `validatePassword returns error for short password`() {
        assertEquals("Must be at least 8 characters", validatePassword("Sh0rt"))
    }
}
```

## Compose UI Testing

```kotlin
class ItemListScreenTest {

    @get:Rule
    val composeTestRule = createComposeRule()

    @Test
    fun `should show loading indicator when loading`() {
        composeTestRule.setContent {
            MaterialTheme {
                // Provide loading state
                ItemListContent(uiState = UiState.Loading)
            }
        }
        composeTestRule.onNodeWithTag("loading").assertIsDisplayed()
    }

    @Test
    fun `should show items when loaded`() {
        val items = createMockItemList(3)
        composeTestRule.setContent {
            MaterialTheme {
                ItemListContent(uiState = UiState.Success(items))
            }
        }
        composeTestRule.onNodeWithText("Item 1").assertIsDisplayed()
        composeTestRule.onNodeWithText("Item 2").assertIsDisplayed()
    }

    @Test
    fun `should show error with retry button`() {
        composeTestRule.setContent {
            MaterialTheme {
                ItemListContent(uiState = UiState.Error("Network error"))
            }
        }
        composeTestRule.onNodeWithText("Something went wrong").assertIsDisplayed()
        composeTestRule.onNodeWithText("Try Again").assertIsDisplayed()
    }
}
```

## Test Structure

```kotlin
class ComponentNameTest {

    // Setup
    private val dependency = mockk<Dependency>()

    // Group: Rendering
    @Test
    fun `should render with default state`() { }

    @Test
    fun `should render loading state`() { }

    // Group: User interactions
    @Test
    fun `should call onSubmit when button clicked`() { }

    // Group: Edge cases
    @Test
    fun `should handle empty data gracefully`() { }
}
```

## Anti-Patterns

```kotlin
// WRONG - Testing mock behavior instead of real behavior
coVerify { mockRepository.getItems() }

// CORRECT - Testing actual output
assertEquals(3, viewModel.uiState.value.data.size)


// WRONG - Duplicated test data
@Test fun test1() { val user = User("1", "John", "john@test.com", UserRole.USER) }
@Test fun test2() { val user = User("2", "Jane", "jane@test.com") } // Missing role!

// CORRECT - Reusable factory
val user = createMockUser(name = "Custom Name")
```

## Running Tests

```bash
# Run all tests
./gradlew test

# Run with coverage
./gradlew koverReport

# Run specific module tests
./gradlew :composeApp:testDebugUnitTest

# Run specific test class
./gradlew test --tests "com.example.ItemListViewModelTest"
```

## Integration with Other Skills

- **compose-ui-patterns**: Test all UI states (loading, error, empty, success)
- **systematic-debugging**: Write test that reproduces bug before fixing
