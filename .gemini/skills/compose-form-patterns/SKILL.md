---
name: compose-form-patterns
description: Compose Multiplatform form handling with validation patterns. Use when building forms, implementing validation, or handling form submission with coroutines.
---

# Compose Form Patterns

## Form State Data Class

Model form state explicitly with a data class:

```kotlin
data class LoginFormState(
    val email: String = "",
    val password: String = "",
    val emailError: String? = null,
    val passwordError: String? = null,
    val isSubmitting: Boolean = false,
    val isValid: Boolean = false
)
```

## Basic Form Setup

```kotlin
@Composable
fun LoginForm(onSubmit: suspend (String, String) -> Unit) {
    var formState by remember { mutableStateOf(LoginFormState()) }

    Column(verticalArrangement = Arrangement.spacedBy(16.dp)) {
        OutlinedTextField(
            value = formState.email,
            onValueChange = { value ->
                formState = formState.copy(
                    email = value,
                    emailError = validateEmail(value)
                ).let { it.copy(isValid = it.emailError == null && it.passwordError == null) }
            },
            label = { Text("Email") },
            isError = formState.emailError != null,
            supportingText = formState.emailError?.let { { Text(it) } },
            keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email),
            singleLine = true
        )

        OutlinedTextField(
            value = formState.password,
            onValueChange = { value ->
                formState = formState.copy(
                    password = value,
                    passwordError = validatePassword(value)
                ).let { it.copy(isValid = it.emailError == null && it.passwordError == null) }
            },
            label = { Text("Password") },
            isError = formState.passwordError != null,
            supportingText = formState.passwordError?.let { { Text(it) } },
            visualTransformation = PasswordVisualTransformation(),
            singleLine = true
        )

        val scope = rememberCoroutineScope()
        Button(
            onClick = {
                scope.launch {
                    formState = formState.copy(isSubmitting = true)
                    try {
                        onSubmit(formState.email, formState.password)
                    } finally {
                        formState = formState.copy(isSubmitting = false)
                    }
                }
            },
            enabled = formState.isValid && !formState.isSubmitting
        ) {
            if (formState.isSubmitting) {
                CircularProgressIndicator(
                    modifier = Modifier.size(16.dp),
                    strokeWidth = 2.dp
                )
                Spacer(modifier = Modifier.width(8.dp))
            }
            Text("Login")
        }
    }
}
```

## Validation Functions

### Common Patterns

```kotlin
fun validateEmail(email: String): String? = when {
    email.isBlank() -> "Email is required"
    !email.matches(Regex("^[\\w-.]+@[\\w-]+\\.[a-zA-Z]{2,}$")) -> "Invalid email address"
    else -> null
}

fun validatePassword(password: String): String? = when {
    password.isBlank() -> "Password is required"
    password.length < 8 -> "Must be at least 8 characters"
    !password.any { it.isUpperCase() } -> "Must contain uppercase letter"
    !password.any { it.isLowerCase() } -> "Must contain lowercase letter"
    !password.any { it.isDigit() } -> "Must contain a number"
    else -> null
}

fun validateRequired(value: String, fieldName: String): String? =
    if (value.isBlank()) "$fieldName is required" else null

fun validateMinLength(value: String, min: Int): String? =
    if (value.length < min) "Must be at least $min characters" else null

fun validatePhoneNumber(phone: String): String? =
    if (!phone.matches(Regex("^\\+?[1-9]\\d{1,14}$"))) "Invalid phone number" else null
```

### Conditional Validation

```kotlin
data class CompanyFormState(
    val hasCompany: Boolean = false,
    val companyName: String = "",
    val companyNameError: String? = null
)

fun validateCompanyName(state: CompanyFormState): String? =
    if (state.hasCompany && state.companyName.isBlank()) "Company name is required"
    else null
```

## ViewModel-Based Form

### For complex forms, manage state in ViewModel:

```kotlin
class CreateItemViewModel(
    private val repository: ItemRepository
) : ViewModel() {

    private val _formState = MutableStateFlow(CreateItemFormState())
    val formState = _formState.asStateFlow()

    private val _snackbarMessage = MutableSharedFlow<String>()
    val snackbarMessage = _snackbarMessage.asSharedFlow()

    fun updateName(name: String) {
        _formState.update {
            it.copy(name = name, nameError = validateRequired(name, "Name"))
                .recalculateValidity()
        }
    }

    fun updateDescription(description: String) {
        _formState.update { it.copy(description = description) }
    }

    fun submit() {
        viewModelScope.launch {
            _formState.update { it.copy(isSubmitting = true) }
            try {
                val state = _formState.value
                repository.createItem(name = state.name, description = state.description)
                _snackbarMessage.emit("Item created")
            } catch (e: Exception) {
                logger.error("createItem failed", e)
                _snackbarMessage.emit("Failed to create item")
            } finally {
                _formState.update { it.copy(isSubmitting = false) }
            }
        }
    }
}
```

## Edit Form with Initial Values

```kotlin
class EditItemViewModel(
    private val repository: ItemRepository,
    private val itemId: String
) : ViewModel() {

    private val _formState = MutableStateFlow(EditItemFormState())
    val formState = _formState.asStateFlow()

    val hasChanges: StateFlow<Boolean> = _formState.map { it.isDirty }.stateIn(
        viewModelScope, SharingStarted.WhileSubscribed(), false
    )

    init {
        viewModelScope.launch {
            val item = repository.getItem(itemId)
            _formState.value = EditItemFormState(
                name = item.name,
                description = item.description ?: "",
                originalName = item.name,
                originalDescription = item.description ?: ""
            )
        }
    }

    fun save() {
        viewModelScope.launch {
            _formState.update { it.copy(isSubmitting = true) }
            try {
                val state = _formState.value
                repository.updateItem(itemId, name = state.name, description = state.description)
                _snackbarMessage.emit("Saved")
            } catch (e: Exception) {
                logger.error("updateItem failed", e)
                _snackbarMessage.emit("Save failed")
            } finally {
                _formState.update { it.copy(isSubmitting = false) }
            }
        }
    }
}
```

## Anti-Patterns

```kotlin
// WRONG - Not showing validation errors
OutlinedTextField(
    value = formState.email,
    onValueChange = { formState = formState.copy(email = it) }
)

// CORRECT - Show errors
OutlinedTextField(
    value = formState.email,
    onValueChange = { /* update + validate */ },
    isError = formState.emailError != null,
    supportingText = formState.emailError?.let { { Text(it) } }
)


// WRONG - Submit button always enabled
Button(onClick = { submit() }) { Text("Submit") }

// CORRECT - Disabled when invalid or submitting
Button(
    onClick = { submit() },
    enabled = formState.isValid && !formState.isSubmitting
) {
    if (formState.isSubmitting) CircularProgressIndicator(Modifier.size(16.dp))
    Text("Submit")
}


// WRONG - No error handling on submit
fun submit() {
    viewModelScope.launch { repository.create(data) }
}

// CORRECT - Handle errors
fun submit() {
    viewModelScope.launch {
        try {
            repository.create(data)
            _snackbarMessage.emit("Created")
        } catch (e: Exception) {
            _snackbarMessage.emit("Failed to save")
        }
    }
}
```

## Integration with Other Skills

- **ktor-networking**: API submission patterns
- **compose-ui-patterns**: Loading/error states
- **kotlin-testing**: Test form validation and submission
