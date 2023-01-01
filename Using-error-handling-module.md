## Initialize / Deinitialize
You should initialize error handling module before all of modules, by calling function `errorInit()`. Function `errorDeinit()` should run after deinitializing all of modules.

### Example

```c
int main(int argc, char** argv)
{
	/* Error module should initialize before any of modules */
	errorInit();
	/* Initialize all of modules */
	ledInit();
	motorInit();
	/* De-initialize all of modules */
	ledDeinit();
	motorDeinit();
	/* Error module should de-initialize after all of modules */
	errorDeinit();
	return 0;
}
```

## Save / Clear error
First of all, all modules, that use error handling mechanism should creates from template, that describes here: [https://github.com/chipsoft/error-handling/wiki/Structure-of-any-C-or-CPP-module](Structure-of-any-C-or-CPP-module). 
To save error you shoud call function _void errorAdd(uint32_t timestamp, uint32_t moduleId, uint16_t errorCode)_, to clear - _void errorClear(void)_.

### Example
```c
void ledSetState(bool state)
{
	errorAdd(getTimestamp(), MODULE_ID, (uint16_t)ERROR_LED_UNDEFINED_STATE);
}
```

```c
void clearAllErrors(void)
{
	errorClear();
}
```

## Fetching errors
