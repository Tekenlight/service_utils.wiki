Tool to specify and generate mapping between lua objects and RDBMS (Currently only Postgresql) tables. 
This tool specifically is used to convert a xml file defining a table into a lua file conceptually containing the same table. In corresponding lua file, columns are in objects. Apart from this, the lua file contains insert, logical delete, delete, update and select statements.

The usage of the tool is as follows : 

 > Usage: gtbl <tbl_xml_file> <common_ref_module> [<output_directory>] \
 > for example :
 > \
 > gtbl BIOP_USER_PROFILE.xml biop/registrar build

