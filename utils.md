Class of of reusable generic methods methods for random number generation

## Synopsis
```
local local rand_utils = require('service_utils.common.utils');
```

## Methods

### rand_utils.get_rand_int()
> ###### DESCRIPTION:
> Generate random integer of 4 bytes
>
> ###### PARAMETERS:
> none
>
> ###### RETURN:
> rand_int: integer

### rand_utils.get_rand_bytes(len);
> ###### DESCRIPTION:
> Generates a random byte buffer of size given by input parameter len
>
> ###### PARAMETERS:
> len: integer
>
> ###### RETURN:
> buf: CDATA (hex_data_s_type\*), hex_data_s_type is defined in lua_schema.core_utils and is used across service_utils as the representation of binary data buffer.


