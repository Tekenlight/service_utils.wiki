### <u>password_generator :</u>

This is a set of reusable functions for random number generation and new password generation.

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
  > Generates a random string of numbers whose length is given in the parameter.
  >
  > ###### PARAMETERS :
  >
  > len(length of required random string of numbers) : integer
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
  > >   Returns random bytes of a given length.
  > >
  > >   ###### PARAMETERS :
  > >
  > >   size : integer
  > >
  > >   ###### RETURN :
  > >
  > >   random bytes
  > >
  > >   ###### ERROR :
  > >
  > >   size should not be nil and size should be integer type.
