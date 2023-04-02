Class to support serialization and deserialization of primitive data elements

## Synopsis
```
local serde = require('service_utils.common.primitive_serde');
```

## Methods

### serde.serialize(value)
> ###### DESCRIPTION:
> Given a data element (atom) used in evlua application, the function serializes the element
> to a format that is neutral to any general lua application
>
> ###### PARAMETERS:
> value: can be one of string, number, boolean, cdata((u)int8\_t, (u)int16\_t, (u)int32\_t, (u)int64\_t, float, "bc bignumber",
>        "duration", "dt\_s\_type\", "hex\_data\_s\_type"
>
> ###### RETURN:
> serialized\_data: table, containing values { sz -> size, sv -> serialized value, tn -> type name }

### serde.deserialize(sv, tn, sz)
> ###### DESCRIPTION:
> Given serailized representation of a datatype, returns the evlua datatype that can be used within the programs
>
> ###### PARAMETERS:
> sz: number, size of the data
> sv: string or number or boolean, serialized value
> tn: string, name of the type
>
> ###### RETURN:
> value: one of string, number, boolean, cdata((u)int8\_t, (u)int16\_t, (u)int32\_t, (u)int64\_t, float, "bc bignumber",
>        "duration", "dt\_s\_type\", "hex\_data\_s\_type"



