Library class to achieve single table CRUD operations

* ### tao_factory.open : 
 >  ##### DESCRIPTION :  
 > Based on the input database and table name returns an object which contains all the prepared statement for the table(includes statement for executing CRUD for the table)
 > ##### PARAMETERS :
 > context : table \
 > database_name : string \
 > table_name : string
 > ##### RETURN :
 > object or false and message.
 > ##### ERROR : 
 > Table definition for <tbl_name> not found.(If the tbl_name passed is not found in the database).

* ### tao_factory.select :
 >  ##### DESCRIPTION : 
 > This function is used to run select query which is retrieved from the table returned from tao_factory.open based on the query parameters passed to the function.
 > ##### PARAMETERS :
 > connection : table \
 > context : table
 > other parameters(for selecting a statement) : string 
 > ##### RETURN :
 > object which is selected
 > ##### ERROR : 
 > Record not found for <params string>.
 > Parameter: <x> of <column> cannot be null.

* ### tao_factory.insert_using_meta : 
 > ##### DESCRIPTION :  
 > This function first maps all the columns of the table with the columns in KKK Insert a record using the insert statement which is retrieved from object from tao_factory.open function.
 > ##### PARAMETERS :
 > connection : table \
 > context : table \
 > object(to be inserted) : table
 > ##### RETURN :
 > true, nil, ret / false, message, ret
 > ##### ERROR : 
 > col_map, context, obj should be nil and should be a table.
 > connection should not be nil.
 > duplicate key value violates unique constraint(Value of key columns should not be duplicate)

* ### tao.raw_update:
* ### tao.update :
* ### tao.update_using_meta :
* ### tao.delete : 
* ### tao.logdel : 
* ### tao.undelete :
* ### tao.get_list : 
