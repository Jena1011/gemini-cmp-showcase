---
name: ktor-networking
description: Ktor HttpClient networking patterns for API calls, content negotiation, and error handling. Use when creating API clients, making network requests, or implementing repository patterns with Ktor.
---

# Ktor Networking Patterns

## Core Rules

1. **Use a single HttpClient instance** - Configure once, reuse everywhere
2. **Always handle errors** - Network calls can fail; surface errors to users
3. **Use Repository pattern** - Separate network logic from UI/ViewModel
4. **Prefer kotlinx.serialization** - Type-safe, multiplatform-compatible

## HttpClient Setup

### Basic Configuration

```kotlin
val httpClient = HttpClient {
    install(ContentNegotiation) {
        json(Json {
            ignoreUnknownKeys = true
            isLenient = true
            prettyPrint = false
        })
    }

    install(Logging) {
        logger = Logger.DEFAULT
        level = LogLevel.INFO
    }

    install(HttpTimeout) {
        requestTimeoutMillis = 30_000
        connectTimeoutMillis = 10_000
    }

    defaultRequest {
        url("https://api.example.com/v1/")
        header("Accept", "application/json")
        contentType(ContentType.Application.Json)
    }
}
```

### Authentication with Token

```kotlin
val httpClient = HttpClient {
    install(ContentNegotiation) { json() }

    install(Auth) {
        bearer {
            loadTokens {
                BearerTokens(tokenStorage.getAccessToken(), tokenStorage.getRefreshToken())
            }
            refreshTokens {
                val response = client.post("auth/refresh") {
                    setBody(RefreshRequest(oldTokens?.refreshToken ?: ""))
                }
                val tokens = response.body<TokenResponse>()
                tokenStorage.saveTokens(tokens.accessToken, tokens.refreshToken)
                BearerTokens(tokens.accessToken, tokens.refreshToken)
            }
        }
    }
}
```

## Data Models with kotlinx.serialization

```kotlin
@Serializable
data class Item(
    val id: String,
    val name: String,
    val description: String? = null,
    @SerialName("created_at")
    val createdAt: String
)

@Serializable
data class CreateItemRequest(
    val name: String,
    val description: String? = null
)

@Serializable
data class ApiResponse<T>(
    val data: T,
    val message: String? = null
)

@Serializable
data class ApiError(
    val error: String,
    val code: Int
)
```

## Repository Pattern

### Repository Interface

```kotlin
interface ItemRepository {
    suspend fun getItems(limit: Int = 20, offset: Int = 0): List<Item>
    suspend fun getItem(id: String): Item
    suspend fun createItem(request: CreateItemRequest): Item
    suspend fun updateItem(id: String, request: CreateItemRequest): Item
    suspend fun deleteItem(id: String)
}
```

### Repository Implementation

```kotlin
class ItemRepositoryImpl(
    private val httpClient: HttpClient
) : ItemRepository {

    override suspend fun getItems(limit: Int, offset: Int): List<Item> {
        val response = httpClient.get("items") {
            parameter("limit", limit)
            parameter("offset", offset)
        }
        return response.body<ApiResponse<List<Item>>>().data
    }

    override suspend fun getItem(id: String): Item {
        val response = httpClient.get("items/$id")
        return response.body<ApiResponse<Item>>().data
    }

    override suspend fun createItem(request: CreateItemRequest): Item {
        val response = httpClient.post("items") {
            setBody(request)
        }
        return response.body<ApiResponse<Item>>().data
    }

    override suspend fun updateItem(id: String, request: CreateItemRequest): Item {
        val response = httpClient.put("items/$id") {
            setBody(request)
        }
        return response.body<ApiResponse<Item>>().data
    }

    override suspend fun deleteItem(id: String) {
        httpClient.delete("items/$id")
    }
}
```

## Error Handling

### Custom Result Wrapper

```kotlin
sealed class NetworkResult<out T> {
    data class Success<T>(val data: T) : NetworkResult<T>()
    data class Error(val message: String, val code: Int? = null) : NetworkResult<Nothing>()
}

suspend inline fun <reified T> safeApiCall(
    crossinline block: suspend () -> T
): NetworkResult<T> {
    return try {
        NetworkResult.Success(block())
    } catch (e: ClientRequestException) {
        val errorBody = e.response.body<ApiError>()
        NetworkResult.Error(errorBody.error, e.response.status.value)
    } catch (e: ServerResponseException) {
        NetworkResult.Error("Server error: ${e.response.status}", e.response.status.value)
    } catch (e: HttpRequestTimeoutException) {
        NetworkResult.Error("Request timed out")
    } catch (e: Exception) {
        NetworkResult.Error(e.message ?: "Unknown error")
    }
}
```

### Usage in ViewModel

```kotlin
class ItemListViewModel(
    private val repository: ItemRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow<UiState<List<Item>>>(UiState.Loading)
    val uiState = _uiState.asStateFlow()

    init { loadItems() }

    fun loadItems() {
        viewModelScope.launch {
            _uiState.value = UiState.Loading
            when (val result = safeApiCall { repository.getItems() }) {
                is NetworkResult.Success -> {
                    _uiState.value = if (result.data.isEmpty()) {
                        UiState.Empty
                    } else {
                        UiState.Success(result.data)
                    }
                }
                is NetworkResult.Error -> {
                    _uiState.value = UiState.Error(result.message)
                }
            }
        }
    }

    fun refresh() = loadItems()
}
```

## Platform-Specific Engine

Use `expect`/`actual` for the HTTP engine:

```kotlin
// commonMain
expect fun createPlatformEngine(): HttpClientEngine

// androidMain
actual fun createPlatformEngine(): HttpClientEngine = OkHttp.create()

// iosMain
actual fun createPlatformEngine(): HttpClientEngine = Darwin.create()

// desktopMain
actual fun createPlatformEngine(): HttpClientEngine = CIO.create()
```

## Anti-Patterns

```kotlin
// WRONG - Creating new client per request
suspend fun getItems(): List<Item> {
    val client = HttpClient() // New client every call!
    return client.get("items").body()
}

// CORRECT - Reuse configured client
class ItemRepositoryImpl(private val httpClient: HttpClient) {
    suspend fun getItems(): List<Item> = httpClient.get("items").body()
}


// WRONG - No error handling
viewModelScope.launch {
    val items = repository.getItems() // Crashes on network error
    _uiState.value = UiState.Success(items)
}

// CORRECT - Wrapped in safeApiCall
viewModelScope.launch {
    when (val result = safeApiCall { repository.getItems() }) {
        is NetworkResult.Success -> _uiState.value = UiState.Success(result.data)
        is NetworkResult.Error -> _uiState.value = UiState.Error(result.message)
    }
}


// WRONG - Blocking call on main thread
fun getItems() = runBlocking { repository.getItems() }

// CORRECT - Suspend function in coroutine scope
fun loadItems() {
    viewModelScope.launch { /* ... */ }
}
```

## Integration with Other Skills

- **compose-ui-patterns**: Loading/error/empty states for network responses
- **kotlin-testing**: Mock repository in tests
- **compose-form-patterns**: Form submission via network
