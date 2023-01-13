#### Library class to achieve SELECT/INSERT/UPDATE/DELETE of one record of a table.

* ### single_crud.fetch :
 >  ##### DESCRIPTION :  
 > It fetches single record out of a table inside a given database. It creates a postgresql statement based on the query_params passed by the user and the primary key column
 > ##### PARAMETERS :
 > self, context, query_params
 > ##### RETURN :
 > true and object(single record) or false and error_message
 > ##### ERROR : 
 > Record not found for <key_column>.

* ### single_crud.add :
 >  ##### DESCRIPTION :  
 > It adds single record into a table. It adds the given object and insert into a table of a given database by creating a query statement
 > ##### PARAMETERS :
 > self, context, obj(object to be added)
 > ##### RETURN :
 > true or false and error message
 > ##### ERROR : 
 > Duplicate Record found for <Key column>.

* ### single_crud.modify : 
 >  ##### DESCRIPTION :  
 > This function modifies a particular record by identifyng it through the input object's key_column and then changing all the updated
 > columns in the table. After the successful modification of the record the version of the record is increamented by 1.
 > ##### PARAMETERS :
 > self, context, obj(object to be added)
 > ##### RETURN :
 > true or false and error message
 > ##### ERROR : 
 > Record not found for <key_column>.