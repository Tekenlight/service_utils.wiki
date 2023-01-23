##### SMTP
This class provides functionality of a SMTP client to connect to a SMTP server and send messages to the server.

##### Initialization & Usage
```
local smtp_params = require('smtp_params');
local smtp_conn_params = smtp_params.client_params.INFO_EMAIL_CLIENT;

local email_client = require(smtp_conn_params.handler);

email_client:sendmail(email_service, email_message)

email_service : A lua table containing url of the service and port number.
email_message : table
```

- #### email_client.sendmail : 
  > ###### DESCRIPTION :
  >
  > This function is responsible for sending the message to the SMTP server on the basis of email service passed as argument.
  >
  > ###### PARAMETERS :
  >
  > email_service : table \
  > for example, gmail_tls = { uri = 'smtp.gmail.com', port = '587' } \
  > email_message : table
  > 
  > ###### RETURN :
  >
  >  true(successful message sent) and false otherwise.
  >
  > ###### ERROR :
  >
  > Could not locate message schema handler(If message handler is not found). \
  > Login Failed.