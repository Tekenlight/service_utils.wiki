Class of of reusable generic methods methods for random number generation

## Synopsis
```
local utils = require('service_utils.common.utils');
```

## Methods

### utils.get\_rand\_int()
> ###### DESCRIPTION:
> Generate random integer of 4 bytes
>
> ###### PARAMETERS:
> none
>
> ###### RETURN:
> rand\_int: integer

### utils.get\_rand\_bytes(len);
> ###### DESCRIPTION:
> Generates a random byte buffer of size given by input parameter len
>
> ###### PARAMETERS:
> len: integer
>
> ###### RETURN:
> buf: CDATA (hex\_data\_s\_type\*), hex\_data\_s\_type is defined in lua\_schema.core\_utils and is used across service\_utils as the representation of binary data buffer.


### utils.os\_name();
> ###### DESCRIPTION:
> Returns the name of OS on which the program is being run (equivalent of uname)
>
> ###### PARAMETERS:
> none
>
> ###### RETURN:
> osname: string

### utils.load\_library(libname, [extension]);
> ###### DESCRIPTION:
> Loads a lua module implmented as a dynamic library.
> It is expected that the loader function is of the format luaopen\_<libname>
>
> ###### PARAMETERS:
> libname: string
> extension: optional, string, in case of OSX dynamic libraries can be of extension dylib or so
             and in linux it is always so
>
> ###### RETURN:
> lib: table, loaded module


