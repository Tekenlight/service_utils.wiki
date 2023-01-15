Library class to achieve single table CRUD operations

* ### tao_factory.open : 
 >  ##### DESCRIPTION :  
 > Based on the input database and table name returns an object which contains all the record in the table
 > ##### PARAMETERS :
 > context, db_name, tbl_name
 > ##### RETURN :
 > object or false and message.
 > ##### ERROR : 
 > Table definition for <tbl_name> not found.(If the tbl_name passed is not found).

* ### tao_factory.select : 
 >  ##### DESCRIPTION :  
 > Selects records from the whole set of record.
 > ##### PARAMETERS :
 > self, context, other parameters.
 > ##### RETURN :
 > object which is selected
 > ##### ERROR : 
 > Record not found for <params string>.
 > Parameter: <x> of <column> cannot be null.

* ### tao_factory.insert : 
 > ##### DESCRIPTION :  
 > This function insert a record into a table after checking that key columns are present in teh input object.
 > ##### PARAMETERS :
 > self, context, obj, col_map
 > ##### RETURN :
 > true, nil, ret / false, message, ret
 > ##### ERROR : 
 > col_map, context, obj should be nil and should be a table.
 > connection should not be nil.
 > duplicate key value violates unique constraint(Value of key columns should not be duplicate)

* ### tao_factory.insert : 
 > ##### DESCRIPTION :  
 > This function insert a record into a table after checking that key columns are present in teh input object.
 > ##### PARAMETERS :
 > self, context, obj, col_map
 > ##### RETURN :
 > true, nil, ret / false, message, ret
 > ##### ERROR : 
 > col_map, context, obj should be nil and should be a table.
 > connection should not be nil.
 > duplicate key value violates unique constraint(Value of key columns should not be duplicate)

* ### tao.insert_using_meta :
* ### tao.raw_update:
* ### tao.update :
* ### tao.update_using_meta :
* ### tao.delete : 
* ### tao.logdel : 
* ### tao.undelete :
* ### tao.get_list : 
