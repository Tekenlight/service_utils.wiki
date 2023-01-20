A minimalist jwt class that manages operations on a JWT token on the server side.  
***encode, decode, deserialize, validat***

## Synopsis
```
local jwt = require('service_utils.jwt.luajwt');
```

### jwt.encode(data, key, [alg]);
>  ##### DESCRIPTION:  
> Serializes the session data in the form of a table into a string (concatenation of header and body JSON strings) and generates MAC (Machine Authentication Code) for  the string data using either the default hashing algorithm 'SHA256' or the one passed in the argument alg

> ##### PARAMETERS:
> data: table  
> key: string, the key to be used in the MAC generation algorithm
> alg: string, supported values are, 'HS256', 'HS384', 'HS512'

> ##### RETURN:
> jwt: string, nil in case of errors
> msg: string, will contain value if jwt is nil

### jwt.deserialize(data, key, [verify]);
> ##### DESCRIPTION:  
> Deserializes a JWT and returns a table containing the data within
>
> ##### PARAMETERS:
> data: string, the encoded JWT string   
> key: string, optional, must be present if verification is required  
> verify: boolean, optional, the token will be verified with the key if true  
>
> ##### RETURN:
> header, body, sig, token
 
### jwt.valid(header, body, sig, key, token);
>  ##### DESCRIPTION:  
>  Validates the input token for correctness
> 
> ##### PARAMETERS:
> header: table, JWT header  
> body: table, JWT body  
> signature: string  
> key: string  
> token: table, array containing different parts of JWT  
>
> ##### RETURN:
> valid: boolean
> msg: error message in case valid is false

### jwt.decode(data, key, verify);
> ##### DESCRIPTION: 
> Decoding of the JWT token, will also validate the token if verify is true
>
> ##### PARAMETERS: 
> data: string, JWT token  
> key: string  
> verify: boolean
>
> ##### RETURN: 
> ***In case of successful decoding***
> body: table  
> header: table  
> sig: string  
> ***In case of unsuccessful decoding***
> status: boolean  
> msg: string  


[back](https://github.com/Tekenlight/service_utils/wiki)
