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