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
 > Record not found for \<params string\>. \
 > Parameter: \<x\> of \<column\> cannot be null.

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
 > col_map, context, obj should be nil and should be a table. \
 > connection should not be nil. \
 > duplicate key value violates unique constraint(Value of key columns should not be duplicate)

* ### tao_factory.raw_update:
 > ##### DESCRIPTION :  
 > This function updates a record with the help of the statement from object retrieved from tao_factory.open.
 > ##### PARAMETERS :
 > context : table \
 > object to be updated : table \
 > columns mapping(optional) : table
 > ##### RETURN :
 > false, msg, ret / true, nil, ret
 > ##### ERROR : 
 > context, object, col_map(if present) should be a table. \
 > \<db_schema\>.\<tbl_name\> : Error : Trying to update a non-exsitent version of the record (when the record is not present in the specified table)

* ### tao_factory.update_using_meta :
 > ##### DESCRIPTION :  
 > The function is same as the raw_update the only differnce here is that columns_mapping is calculated within the function with a help of a substitute parameter object_meta(containing reference to the element namespace and element in the xsd file of the module). 
 > ##### PARAMETERS :
 > context : table \
 > object to be updated : table \
 > object_meta(object containing element name, namespace etc) : table \
 > connection : table
 > ##### RETURN :
 > false, msg, ret / true, nil, ret
 > ##### ERROR : 
 > context, object, object_meta should be a table. \
 > \<db_schema\>.\<tbl_name\> : Error : Trying to update a non-exsitent version of the record.

* ### tao_factory.delete : 
 > ##### DESCRIPTION :  
 > This function deletes a particular record which has been sent in the parameter and the table containing the record enables physical deletion of the record in its table defination.  
 > ##### PARAMETERS :
 > context : table \
 > object to be deleted : table \
 > connection : table
 > ##### RETURN :
 > false, msg, ret / true, nil, ret
 > ##### ERROR : 
 > context and object should be a table. \
 > \<db_schema\>.\<tbl_name\> : Error :Trying to delete a non existent or an older version of the record.

* ### tao_factory.logdel : 
 > ##### DESCRIPTION :  
 > The function also deletes the record like tao_factory.delete, but not physically. This function turns the flag deleted of the record to true, hence logically deleting the record. Table with the option of soft delete has an extra column deleted(boolean).  
 > ##### PARAMETERS :
 > context : table \
 > object to be deleted : table \
 > connection : table
 > ##### RETURN :
 > false, msg, ret / true, nil, ret
 > ##### ERROR : 
 > context and object should be a table. \
 > \<db_schema\>.\<tbl_name\> : Error :Error : Did not find the correct undeleted version of the record for logical delete.

* ### tao_factory.undelete :
 > ##### DESCRIPTION :  
 > tao_factory.undelete logically undeletes the record which has been deleted previously by tao_factory.logdel  
 > ##### PARAMETERS :
 > context : table \
 > object to be deleted : table \
 > connection : table
 > ##### RETURN :
 > false, msg, ret / true, nil, ret
 > ##### ERROR : 
 > context and object should be a table. \
 > \<db_schema\>.\<tbl_name\> : Error :Error : Did not find the correct deleted version of the record for logical undelete.
