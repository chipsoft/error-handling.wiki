For development purpuses it's better to use macros for error handling like in Rust: `PANIC()`, `TODO()`, `UNIMPLEMENTED()`.
Each of this macros have two version. For debug and fort release. And behavior of each version is different.

## PANIC

PANIC macros is using to stop program execution and in debug version and reboot device in case release version. In both cases error message is printed (crt, flash, nvram,...)
It's possible to disable printing message by undefine `config_PANIC_PRINT_MESSAGE` in file _error_macros_config.h_.

### Example:

```cif (a == 0) PANIC("Division by zero");
int b = c / a;```

## TODO

