It is a class which provides a functionality to get a message from a message literal ID. The table literals containing message ID to message mapping is defined by the user. This class enables reusability of messages.

## Initialization & Usage

In literals.lua
```
local msf = require('service_utils.common.msg_literal');
local literals = {
ELEMENT_MANDATORY = "Element is mandatory"
}
return msf.new(literals);
```

In the other file where the user wants to get message from message ID
```
local literals = require('service_common.literals');

local msg = literals:format('ELEMENT_MANDATORY');

```
## Methods

### msg_literal:format(id, ...)
> ###### DESCRIPTION:
>
> This function returns a message string by its ID, from a file.
>
> ###### PARAMETERS:
> Literal ID : string
> Variable arguments which can be used in the message
>
> ###### RETURN:
> Message