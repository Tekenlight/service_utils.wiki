### <u> user_context : </u>

A lua class that contains access to the operating environment (user session, database connection) for an application service.

### <u>pagination :</u>

It is a simple and effective way to make large amounts of content more manageable and user-friendly. Server-side pagination is appropriate for large data sets providing faster initial page load.
Pagination is achieved in Server by using the variables OFFSET and FETCH.

Whenever we fetch a FRAME , the FRAME contains an OFFSET and RECORDSPERFRAME

OFFSET: tells the query where to start fetching records, or number of records to skip.value must be greater than or equal to 1.

RECORDSPERFRAME: tells the query how many records needed , starting at the point after OFFSET.

- #### get_req_frame_num :
  > ###### DESCRIPTION :
  >
  > This functions retreives the index of the frame to be fetched.
  >
  > ###### PARAMETERS :
  >
  > nil
  >
  > ###### RETURN :
  >
  > req_frame_num
  >
  > ###### ERROR :
  >
  > self should not be nil and the type must be a table.
- #### get_req_num_recs_frame :

  > ###### DESCRIPTION :
  >
  > It returns the number of records per frame as requested (by default it is 1000).
  >
  > ###### PARAMETERS :
  >
  > nil
  >
  > ###### RETURN :
  >
  > req_num_recs_per_frame
  >
  > ##### ERROR :
  >
  > self should not be nil and the type must be a table.

- ### get_connection :
  > ###### DESCRIPTION :
  >
  > This is a function that forms and returns the connection to the database.
  >
  > ###### PARAMETERS :
  >
  > user context(connection object) : table \
  > name of the database : string
  >
  > ###### RETURN :
  >
  > req_frame_num
  >
  > ###### ERROR :
  >
  > uc(user_context) should not be nil and should be a table Db_name should not be nil and should be a string. Uc.db_connections[db_name].conn should not be nil.
- ## commit :
  > ###### DESCRIPTION :
  >
  > The commit() function is to save the current state of the database to the server. The database cannot regain its previous state after its execution of commit.
  >
  > ###### PARAMETERS :
  >
  > database name : string
  >
  > ###### RETURN :
  >
  > nil
  >
  > ###### ERROR :
  >
  > self should not be nil. Db_name should not be nil
- ## rollback :
  > ###### DESCRIPTION :
  >
  > rollback() function is used to roll back the current transaction state if any error occurred during the execution of a transaction.
  >
  > ###### PARAMETERS :
  >
  > database name : string
  >
  > ###### RETURN :
  >
  > nil
  >
  > ###### ERROR :
  >
  > self should not be nil. Db_name should not be nill
- ### get_seq_nextval :
  > ###### DESCRIPTION :
  >
  > The get_seq_nextval() function returns the next value in the sequence for that particular database and table by checking the current transaction state.
  >
  > ###### PARAMETERS :
  >
  > databse name : string \
  > sequence name : string
  >
  > ###### RETURN :
  >
  > next value of the sequence
  >
  > ###### ERROR :
  >
  > self ~= nil and type(self) == 'table'
  > Db_name and seq_name should not be nil and should be a string
- ### get_systimestamp:
  > ###### DESCRIPTION :
  >
  > the get_systimestamp() function returns the current system timestamp of the server on which the server database instance is installed.
  >
  > ###### PARAMETERS :
  >
  > db_name : string
  >
  > ###### RETURN :
  >
  > system timestamp
  >
  > ###### ERROR :
  >
  > self and db_name should not be nil.
- ### get_sysdate:
  > ###### DESCRIPTION :
  >
  > The get_sysdate() function returns the current date from a database.
  >
  > ###### PARAMETERS :
  >
  > db_name : string
  >
  > ###### RETURN :
  >
  > system date
  >
  > ###### ERROR :
  >
  > self and db_name should not be nil.
