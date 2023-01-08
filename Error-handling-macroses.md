For development purpuses it's better to use macros for error handling like in Rust: `PANIC()`, `TODO()`, `UNIMPLEMENTED()`.
Each of this macros have two version. For debug and fort release. And behavior of each version is different.

## PANIC

PANIC macros is using to signaling about some critical issue (division by zero, unrecoverable error, etc). In this case program stop execution and in debug version and reboot device in case release version. In both cases error message is printed (crt, flash, nvram, etc).
It's possible to disable printing message by undefine `config_PANIC_PRINT_MESSAGE` in file _error_macros_config.h_.

### Example:

```c
if (a == 0) PANIC("Division by zero")
int b = c / a;
```

Macros also have version without text parameter: PANIC_().

### Example:

```c
if (a) PANIC_()
```

## TODO
TODO macros is using to signaling about try to run code, that will plan to do. In this case program stop execution and in debug version and reboot device in case release version. In both cases error message is printed (crt, flash, nvram, etc).
It's possible to disable printing message by undefine `config_TODO_PRINT_MESSAGE` in file _error_macros_config.h_.

### Example:

```c
void calculateMagicNumbers(void)
{
    TODO("We need to implement this function")
}
```

Macros also have version without text parameter: TODO_().

### Example:

```c
void calculateMagicNumbers(void)
{
    TODO_()
}
```

## UNIMPLEMENTED()
TODO macros is using to signaling about try to run code, that not implemented yet and we not plan to do this. In this case program stop execution and in debug version and reboot device in case release version. In both cases error message is printed (crt, flash, nvram, etc).
It's possible to disable printing message by undefine `config_TODO_PRINT_MESSAGE` in file _error_macros_config.h_.

### Example:

```c
if (magicNumber > 100)
{
    UNIMPLEMENTED("We did not plan to implement this feature")
}
```

Macros also have version without text parameter: UNIMPLEMENTED_().

### Example:

```c
if (magicNumber > 100)
{
    UNIMPLEMENTED_()
}
```

## ASSERT

ASSERT macros is using to signaling about some critical issue by evaluate logic expression. If result evaluation is FALSE, than program stop execution and in debug version and reboot device in case release version. In both cases error message is printed (crt, flash, nvram, etc).
It's possible to disable printing message by undefine `config_ASSERT_PRINT_MESSAGE` in file _error_macros_config.h_.

### Example:

```c
ASSERT(a)
int b = c / a;
```

## User defined function to work with macroses
To work with these macroses you need to define custom function `void print_error_message(const char* error_type, const char* message, const char* file_name, int line)`, `void reboot_device(void)`.

### Example

```c
void print_error_message(const char* error_type, const char* message, const char* file_name, int line)
{
	/* Different actions for release and debug build */
#ifdef _DEBUG
	/* Show error to developer */
	fprintf(stderr, "%s: %s (file %s, line %d)\n", error_type, message, file_name, line);
#else
	/* Possibly save error to eeprom/external memory */
	printf("Save error to eeprom: %s: %s (file %s, line %d)\n", error_type, message, file_name, line);
#endif
}
```

```c
void reboot_device(void)
{
	printf("Reboot device\n");
}
```