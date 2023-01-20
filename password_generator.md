Class of of reusable generic methods methods for random number generation and new password generation.

## Synopsis
```
local local pw_generator = require('service_utils.common.password_generator');
```

## Methods

### pw_generator.generate_pw()
> ###### DESCRIPTION:
> Generate random password every time using the combination of letters, number and symbols ("!","@","#","$","%","^","&","\*","/"). The length of the password generated is 10.
>
> ###### PARAMETERS:
> none
>
> ###### RETURN:
> password: string

### pw_generator.gen_rand_num_str(len);
> ###### DESCRIPTION:
> Generates a random string of numbers whose length is given in the parameter.
>
> ###### PARAMETERS:
> len: integer
>
> ###### RETURN:
> numer_string: string


