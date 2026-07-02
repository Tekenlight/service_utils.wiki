Tool to specify and generate mapping between lua objects and RDBMS (Currently only Postgresql) tables. \
\
This tool specifically is used to convert a xml file defining a table into a lua file conceptually containing the same table. In corresponding lua file, columns are in objects. Apart from this, the lua file contains insert, logical delete, delete, update and select statements.
This tool also creates a sql file to create the table in the database of postgresql.

The usage of the tool is as follows : 
```
 usage: gtbl [-b 0/1] [-d <output_directory>] file
 -b: build_mode be set to 0 or 1, when set to 1, the output will be written in appropriate package directory structure
 -d: when used an output directory can be specified where the output will be written

```

Sample xml file : 
```
<?xml version="1.0" encoding="UTF-8"?>
<ns:tbldef xmlns:ns="http://evpoco.tekenlight.org/tbl_spec"
                name="<tablename, e.g.BIOP_COMPANIES>" database_schema="<name of database schema, e.g. BIOP_ADMIN>" tablespace="<tablesace name, e.g. master>" package="<name of the package, e.g. biop.registrar.tbl>">
    <columns soft_del="true/false" creation_fields="true/false" update_fields="true/false" internal_id="true/false" enable_audit="true/false">
        <column name="<first column name, e.g. org_id>" type="<first column type, e.g. org_id_type>" key_column="true/false">
            <doc>Documentation (if required)<doc/>
        </column>
        <column name="<second column name, e.g. org_name" type="<second column type, e.g. org_name_type>">
            </doc>
        </column>
        <column name="<nth column name, e.g. city" type="<nth column type, e.g. ref_code_type>">
            <doc/>
        </column>
    </columns>
   
    <indexes>
        <index name="<name of the index, e.g. IDX_COMPANIES_ORG_NAME>" unique="true/false" tablespace="<name of the tablespace, e.g. master>">
            <index_column name="org_name"/>
            <index_column name="city"/>
        </index>
    </indexes>
</ns:tbldef>

```

Each element and attribute is briefly defined below : 
* **tbldef** : tbldef is the root element in the xml that holds all the columns and indexes.
  * name : This attribute takes the name for the table for which user is creating the xml file.
  * database\_schema : Tells about the database schema under which table is to be made.
  * tablespace : This attribute takes the tablespace name.
  * package : A typical package looks like : 
    
    > \<product\>.\<module\>.\<target\_directory> \
    > for example : 
    > biop.registrar.tbl
  * enable\_audit : optional, boolean, if set to true audit log of table operations are generated and kept in context
* **columns** : This is the element which encloses all the columns. This elements has four attributes all the attributes are boolean
  * internal\_id : If the user want to create one more automatically created column "id" pass true else false.
  * soft\_del : True if the user wants the deletion to be a soft delete, false for a physical delete.
  * creation\_fields : True if the user wants to add columns creation\_uid and creation\_time(maintained automatically).
  * update\_fields : True if the user wants to add columns update\_uid and update\_time(maintained automatically).
  * enable\_audit : True if the user wants to add columns update\_uid and update\_time(maintained automatically).
* **column** : Each column element depicts each column in the table.
  * name : It takes name of the column.
  * type : It takes the type of the column.
  * key\_column : It takes boolean value, user has to pass true for primary key columns(default value is false).
  * default\_value : It takes default value for a column. If the user sets a default value for a column, then if during insertion of a record the column value is not passed it will take its default\_value.
* **indexes** : Encloses all the index elements.
* **index** : Encloses columns that can be used for indexing.
  * unique : This attribute takes boolean value. User ought to pass true if the index is needed to be unique.(Duplicate insertion for index\_columns enclosed will through error)
  * tablespace : Takes the name of the tablespace.
* **index_column** : It is the element which has only one attribute to take the name of the element inside index element.
  * name : Name of the index column.
