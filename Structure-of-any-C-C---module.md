For error handling each C/C++ file considering as a module. Each module have own error codes. This avoid additional dependencies.

```c/* Define MODULE_ID_MACROS macros */
/* Macros MODULE_ID_MACROS should not be defined! We check this condition */
#ifndef MODULE_ID
#define MODULE_ID (hash_string("INSERT_FILE_NAME_HERE_WITHOUT_PATH"))
#else
#error MODULE_ID already defined. Check MODULE_ID in other files!
#endif

#include "error_ringbuffer.h"
#include "error_macros.h"
#include "error_handle.h"

/*
 * Define all error codes for LED module here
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

#undef MODULE_ID
```