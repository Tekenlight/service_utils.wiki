Utility class containing implementation of useful cryptographic functions

## Synopsis
```
local crypto_utils = require('service_utils.crypto.crypto_utils');
```

## Methods

### crypto\_utils.form\_rsa\_key\_pair(modulus)
> ###### DESCRIPTION:
> Generates a pair of RSA public and private keys of given modulus
>
> ###### PARAMETERS:
> modulus: integer, values one of 512, 1024, 2048, 4096
>
> ###### RETURN:
> key\_pair: table, containing values, pub\_key and prv\_key

### crypto\_utils.get\_rsa\_pub\_key(rsa\_pub\_key)
> ###### DESCRIPTION:
> Converts the input public key in userdata format to base64 encoded string
>
> ###### PARAMETERS:
> rsa\_pub\_key: userdata
>
> ###### RETURN:
> out\_pub\_key: string

### crypto\_utils.get\_rsa\_prv\_key(rsa\_prv\_key)
> ###### DESCRIPTION:
> Converts the input private key in userdata format to base64 encoded string
>
> ###### PARAMETERS:
> rsa\_prv\_key: userdata
>
> ###### RETURN:
> out\_prv\_key: string

### crypto\_utils.form\_rsa\_key\_from\_public\_key(rsa\_pub\_key)
> ###### DESCRIPTION:
> Converts string (base64) public key to rsa\_keyuserdata format
>
> ###### PARAMETERS:
> rsa\_pub\_key: string (base64)
>
> ###### RETURN:
> out\_pub\_key: userdata (of type "rsa\_key")

### crypto\_utils.form\_rsa\_key\_from\_private\_key(rsa\_prv\_key)
> ###### DESCRIPTION:
> Converts string (base64) private key to rsa\_keyuserdata format
>
> ###### PARAMETERS:
> rsa\_prv\_key: string (base64)
>
> ###### RETURN:
> out\_prv\_key: userdata (of type "rsa\_key")

### crypto\_utils.generate\_symmetric\_key(algorithm)
> ###### DESCRIPTION:
> Generates a symmetric key of using the given valid algorithm,
> all symmetric ciphers supported by OpenSSL are supported
>
> ###### PARAMETERS:
> algorithm: string
>
> ###### RETURN:
> symmetric\_cipher\_key: userdata (of type "cipher\_key")

### crypto\_utils.generate\_aes\_key(size)
> ###### DESCRIPTION:
> Generates an AES symmetric key of given size
>
> ###### PARAMETERS:
> size: integer, 128, 192, 256
>
> ###### RETURN:
> symmetric\_cipher\_key: userdata (of type "cipher\_key")

### crypto\_utils.encrypt\_plain\_text(plain\_text, symmetric\_key)
> ###### DESCRIPTION:
> Encrypts the input plain text using the symmetric\_key and returns the memory buffer
>
> ###### PARAMETERS:
> plain\_text: string
> symmetric\_key: userdata of type cipher\_key
>
> ###### RETURN:
> ct: userdata, buffer containing exrypted bytes
> len: integer, size of data in the buffer
> ct\_s: userdata, reference to structure containing excrypted data of type hex\_data\_s\_type

### crypto\_utils.b64\_encrypt\_plain\_text(plain\_text, symmetric\_key)
> ###### DESCRIPTION:
> Encrypts the input plain text using the symmetric\_key and returns the memory buffer
>
> ###### PARAMETERS:
> plain\_text: string
> symmetric\_key: userdata of type cipher\_key
>
> ###### RETURN:
> enc\_s: string, base64 encoding of cnrypted buffer

### crypt\_utils.decrypt\_cipher\_text(cipher\_text, symmetric\_key)
> ###### DESCRIPTION:
> Decryts the input cipher text (of type userdata, "cipher\_text") using the symmetric\_key and returns
> the plain text as a string
>
> ###### PARAMETERS:
> cipher\_text: userdata, "cipher\_text"
> symmetric\_key: userdata of type cipher\_key
>
> ###### RETURN:
> plain\_text: string

### crypt\_utils.decrypt\_hex\_s\_cipher\_text(ct\_s, symmetric\_key)
> ###### DESCRIPTION:
> Decryts the input cipher text (of type hex\_data\_s\_type) using the symmetric\_key and returns
> the plain text as a string
>
> ###### PARAMETERS:
> ct\_s: userdata, "hex\_data\_s\_type"
> symmetric\_key: userdata of type cipher\_key
>
> ###### RETURN:
> plain\_text: string

### crypt\_utils.decrypt\_b64\_cipher\_text(b64\_cipher\_text, symmetric\_key)
> ###### DESCRIPTION:
> Decryts the input base64 encoded cipher text using the symmetric\_key and returns
> the plain text as a string
>
> ###### PARAMETERS:
> b64\_cipher\_text: string
> symmetric\_key: userdata of type cipher\_key
>
> ###### RETURN:
> plain\_text: string

### cyrpto\_utils.rsa\_encrypt\_symmetric\_key(symmetric\_key, rsa\_pub\_key)
> ###### DESCRIPTION:
> Encrypts the input symmetric key (userdata "cipher\_key") using the rsa public key
>
> ###### PARAMETERS:
> symmetric\_key: userdata ("cipher\_key")
> rsa\_pub\_key: userdata ("rsa\_key")
>
> ###### RETURN:
> cipher\_text: userdata ("cipher\_text")
> len: integer, size of bytes in the buffer
> ct\_s: userdata, cipher text in "hex\_data\_s\_type" format

### cyrpto\_utils.rsa\_b64\_encrypt\_symmetric\_key(symmetric\_key, rsa\_pub\_key)
> ###### DESCRIPTION:
> Encrypts the input symmetric key (userdata "cipher\_key") using the rsa public key
> The output is returned in b64 encoded string format
>
> ###### PARAMETERS:
> symmetric\_key: userdata ("cipher\_key")
> rsa\_pub\_key: userdata ("rsa\_key")
>
> ###### RETURN:
> b64\_string: string

### crypto\_utils.rsa\_decrypt\_enc\_symmetric\_key(e\_symm\_key, rsa\_prv\_key)
> ###### DESCRIPTION:
> Decrypts the encypted symmetric key using rsa private key
>
> ###### PARAMETERS:
> e\_symm\_key: userdata ("cipher\_text")
> rsa\_prv\_key: userdata ("rsa\_key")
>
> ###### RETURN:
> symm\_key: userdata ("cipher\_key")

### crypto\_utils.rsa\_decrypt\_hex\_s\_enc\_symmetric\_key(kex\_s\_e\_symm\_key, rsa\_prv\_key)
> ###### DESCRIPTION:
> Decrypts the encypted symmetric key using rsa private key
>
> ###### PARAMETERS:
> kex\_s\_e\_symm\_key: userdata (of type hex\_data\_s\_type)
> rsa\_prv\_key: userdata ("rsa\_key")
>
> ###### RETURN:
> symm\_key: userdata ("cipher\_key")

### crypto\_utils.rsa\_decrypt\_b64\_enc\_symmetric\_key(b64\_e\_symm\_key, rsa\_prv\_key)
> ###### DESCRIPTION:
> Decrypts the encypted symmetric key using rsa private key
>
> ###### PARAMETERS:
> b64\_e\_symm\_key: string (b64 representation of encrypted symmetric key)
> rsa\_prv\_key: userdata ("rsa\_key")
>
> ###### RETURN:
> symm\_key: userdata ("cipher\_key")

### crypto\_utils.s\_sha\_hash(input, salt, length)
> ###### DESCRIPTION:
> Generates a SHA hash of type, 1, or 256, or 384 or 512 using salt
>
> ###### PARAMETERS:
> input: stirng (data to be hashed)
> salt: string
> length: integer, (oneof 1, 256, 384 o4 512)
>
> ###### RETURN:
> digest: string


