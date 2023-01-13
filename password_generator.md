### <u>password_generator :</u>

A set of reusable functions for random number generation and new password generation.

- ### generate_pw:

  > ###### DESCRIPTION :
  >
  > Generate random password every time using the combination of letters, number and symbols ("!","@","#","$","%","^","&","\*","/"). The length of the password is 10.
  >
  > ###### PARAMETERS :
  >
  > nil
  >
  > ###### RETURN :
  >
  > password
  >
  > ###### ERROR :
  >
  > nil

- ### gen_rand_num_str:

  > ###### DESCRIPTION :
  >
  > Generates a random string whose length is given in the parameter.
  >
  > ###### PARAMETERS :
  >
  > len(length of needed string)
  >
  > ###### RETURN :
  >
  > otp
  >
  > ###### ERROR :
  >
  > length should not be nil and should be an integer only.

- ### utils :

  > ###### DESCRIPTION :
  >
  > It is a utility used for generation of random integers and generation of random number of bytes.
  >
  > > - #### get_rand_int:
  > >
  > >   returns random number as the output.
  > >
  > >   ###### PARAMETERS :
  > >
  > >   nil
  > >
  > >   ###### RETURN :
  > >
  > >   random number
  > >
  > >   ###### ERROR :
  > >
  > >   nil
  > >
  > > - #### get_rand_bytes:
  > >
  > >   gives random bytes of a given length.
  > >
  > >   ###### PARAMETERS :
  > >
  > >   size
  > >
  > >   ###### RETURN :
  > >
  > >   random bytes
  > >
  > >   ###### ERROR :
  > >
  > >   size should not be nil and size should be integer type.
