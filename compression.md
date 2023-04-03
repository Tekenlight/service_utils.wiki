Class to support compression and decompression of text and binary data

## Synopsis
```
local compression = require('service_utils.common.compression');
```

## Methods

### compression.compress\_data(data)
> ###### DESCRIPTION:
> Compresses the given input data of type string or cdata(hex\_data\_s\_type)
>
> ###### PARAMETERS:
> data: can be one of string, cdata("hex\_data\_s\_type")
>
> ###### RETURN:
> compressed\_data: cdata("hex\_data\_s\_type")

### compression.uncompress\_text\_data(buffer)
> ###### DESCRIPTION:
> Given compressed data buffer of type cdata("hex\_data\_s\_type") decompresses it to a lua string
>
> ###### PARAMETERS:
> buffer: cdata("hex\_data\_s\_type")
>
> ###### RETURN:
> text: string

### compression.uncompress\_binary\_data(buffer)
> ###### DESCRIPTION:
> Given compressed data buffer of type cdata("hex\_data\_s\_type") decompresses it to a cdata("hex\_data\_s\_type")
>
> ###### PARAMETERS:
> buffer: cdata("hex\_data\_s\_type")
>
> ###### RETURN:
> decompressed\_data: cdata("hex\_data\_s\_type")



