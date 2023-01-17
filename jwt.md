### <u> JWT : </u> 
#### A minimalist jwt class that generates, sign and verify jwt tokens.

* ### encode :
 >  ##### DESCRIPTION :  
 > It encodes the data based on the algorithm that has been passed in the argument.
 > Default algorithm is HS256.
 > ##### PARAMETERS :
 > data to be encoded : table \
 > key : string \
 > alg(algorithm) : string
 > ##### RETURN :
 > encoded data or nil.
 > ##### ERROR : 
 > Argument #1 must be table (data should be a table)  
 > Argument #2 must be string (Key should be a string)

* ### deserialize :
 >  ##### DESCRIPTION :  
 >  It is a function that as the name suggests deserializes data and returns the token.
 >  Token consists of 3 parts namely : the header, the body and signature . It splits the
 >  data into these 3 parts and returns the decoded parts(parts are encoded in base64).
 > ##### PARAMETERS :
 > data : table \
 > key : string \
 > verify : boolean
 > ##### RETURN :
 > header, body, sig, token
 > ##### ERROR : 
 > Argument #1 must be table (data should be a table)  
 > Argument #2 must be string (Key should be a string)
 
 * ### valid :
 >  ##### DESCRIPTION :  
 >  This function validates a jwt token. It returns true if all the checks are passed
 >  otherwise this function will return false along with the error message.
 > ##### PARAMETERS :
 > header : table \
 > body : table \
 > signature : table \
 > key : string \
 > token : table
 > ##### RETURN :
 > returns true/false, {Error Message}
 > ##### ERROR : 
 > Invalid typ (header.type is nil or equal to “JWT”)
 > Invalid alg (header.alg is nil or is not a string)
 > exp must be number (body.exp is not a number)
 > nbf must be number (body.nbf is not a number)
 > Algorithm not supported (if header.alg is not supported)
 > Invalid Signature (if signature is invalid)
 > Not acceptable by exp (if os.time and body.exp >= body.exp)
 > Not acceptable by nbf (if body.nbf and os.time() < body.nbf)   

* ### decode : 
 > ##### DESCRIPTION : 
 > This function uses above functions only. First it calls deserialize function to
 > deserialize the data based on the key. Then if the caller passed verify as true then
 > it validates the token through function “valid”.
 > ##### PARAMETERS : 
 > data : table \ 
 > key : string \
 > verify : boolean
 > ##### RETURN : 
 > body, header, sig(signature)
 > ##### ERROR : 
 > Union of valid and deserialize as these two functions are used in function decode.


[back](https://github.com/Tekenlight/service_utils/wiki)