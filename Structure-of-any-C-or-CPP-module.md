For error handling each C/C++ file considering as a module. Each module have own error codes. This avoid additional dependencies.

Here is template for any C or C++ files with error handling:
```c
/* Define MODULE_ID_MACROS macros */
/* Macros MODULE_ID_MACROS should not be defined! We check this condition */
#ifndef MODULE_ID
#define MODULE_ID (hash_string("INSERT_FILE_NAME_HERE_WITHOUT_PATH"))
#else
#error MODULE_ID already defined. Check MODULE_ID in other files!
#endif

#include "error_macros.h"
#include "error_handle.h"

/*
 * Define all error codes for module here
 */
enum ErrorCode 
{
	ERROR_MODULE_NAME_ERROR1 = 0,
	ERROR_MODULE_NAME_ERROR2,
	ERROR_MODULE_NAME_ERROR3,
        /* Insert other error codes here */
};

/*
* Insert module functions here
*/

/* Every module should undefine MODULE_ID macros to use it in another modules */
#undef MODULE_ID
```
You need to define in this template:
* Module name in line `#define MODULE_ID (hash_string("INSERT_FILE_NAME_HERE_WITHOUT_PATH"))` INSERT_FILE_NAME_HERE_WITHOUT_PATH should be only filename without path. For example, _led.c_, _motor.c_, etc.
* `enum ErrorCode`, that contain all possible error codes.
* Define all module functions.

You can find examples of modules here: [led.c](https://github.com/chipsoft/error-handling/blob/master/error-handling/led.c), [motor.c](https://github.com/chipsoft/error-handling/blob/master/error-handling/motor.c)

MODULE_ID must be unique identifier to determinate, in which module error is appear. Because of this at the end of any module ww indefine `MODULE_ID`
MODULE_ID is calculated as hash of file name.
To approach unique value for MODULE_ID, we additionally add check condition in compile time: `#error MODULE_ID already defined. Check MODULE_ID in other files!`