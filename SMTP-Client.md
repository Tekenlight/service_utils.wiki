This class enables a SMTP client to login to a SMTP server and send mesages through the server.
Without an SMTP server, user cannot send your email to its destination. When user send message from email client, email messages get automatically converted into a string of codes and are transferred to SMTP server. There, the codes are processed accordingly, and the message is relayed to the correct email address. If there is no outbound SMTP server, then the email message cannot be sent to the recipient and could even get lost in the conversion process.

- #### smtp_client_session.login : 
  > ###### DESCRIPTION :
  >
  > The function logs in the client in the server.
  >
  > ###### PARAMETERS :
  >
  > connection object(self) : table \
  > method : string \ 
  > user_name : string \
  > password : string
  >
  > ###### RETURN :
  >
  > false, msg or true 
  >
  > ###### ERROR :
  >
  > Invalid method(Method of login is not supported). Following are the supported methods : 
  > * AUTH_NONE
  > * AUTH_CRAM_MD5
  > * AUTH_CRAM_SHA1
  > * AUTH_LOGIN
  > * AUTH_PLAIN
  > * AUTH_XOAUTH2
  > Invalid user_name(User name is not a string). \
  > Invalid password(password is not a string).

- #### smtp_client_session.send_message : 
  > ###### DESCRIPTION :
  >
  > The function sends a message to a particular email address.
  >
  > ###### PARAMETERS :
  >
  > connection object(self) : table \
  > mail_message : table
  >
  > ###### RETURN :
  >
  > true, msg / false, msg
  >
  > ###### ERROR :
  >
  > Could not send email message.
 
- #### smtp_client_session.new : 
  > ###### DESCRIPTION :
  >
  > This function establishes a new connection with the smtp server based on the host and port provided.
  >
  > ###### PARAMETERS :
  >
  > connection type : string \
  > host : string \
  > port : integer \
  > name(for the connection) : string
  >
  > ###### RETURN :
  >
  > named connection, throws error which can be caught by pcall.
  >
  > ###### ERROR :
  >
  > Unable to connect to SMTP server "host : port".