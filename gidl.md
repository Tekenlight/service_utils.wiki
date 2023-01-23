Commandline tool theat generates REST API mapping to service_utils based lua classes

```
usage: gidl [-b 0/1] [-d <output_directory>] file
-b: build_mode be set to 0 or 1, when set to 1, the output will be written in appropriate package directory structure
-d: when used an output directory can be specified where the output will be written
```


An idl file(.xml) is written to specify all the methods for a particular entity. This file is converted into lua file when user runs gidl

| element | Child elements | attributes |
|---------|----------------|------------|
| host_config_rec | host, port, secure | nil |
| interface | documentation, method | name, db_schema_name, package |
| documentation | nil | nil |
| method | documentation, query_params, input, output | name, transactional, db_schema_name, http_method |
| output | nil | namespace, name | 
| input | nil | namespace, name, mandatory | 
| host_url | nil | nil |
| host_ipv4_address | nil | nil |
| input_source | nil | nil |
| error_response | error_message | nil | 
| error_message | nil | nil | 

Each attribute and element is defined briefly below : 

* **host_config_rec** : Host config defines the configuration properties.
	* **host** : Sets host in properties file.
	* **port** : Sets port number in properties file.
	* **secure** : Sets secure flag in properties file. (true/false)
* **interface** : One interface corresponds to one method in the xml file.
  * name : Takes name of the module.
  * db_schema_name : Name of the database schema.
  * package : package is <product_name>.<repository_name>
* **documentation** : This elements encloses all the documentation text.
* **method** : Each method element corresponds to one method for a particular entity.
  * name : name of the method.
  * transactional : Takes boolean value true(if the method is transactional with the database).
  * db_schema_name : To specify the name of the database_schema.
  * http_method : It takes the http_method value.(GET, PUT, POST, DELETE)
* **output** : This element has the reference to the xsd element which defines all the sub-elements(basically defines all the column of the table). This will contain the expected output.
  * namespace : Reference to the namespace containing the xsd element.
  * name : name of the xsd element.
* **input** : This element has the reference to the xsd element which defines all the sub-elements(basically defines all the column of the table). This will contain the expected input.
  * namespace : Reference to the namespace containing the xsd element.
  * name : name of the xsd element.
  * mandatory : Boolean value(true if the input is necessary).
* **host_url** : Element host_url type is xsd:anyURI type.
* **error_response** : Error response contains the error message element.
* **error_message** : Error message element contains the error message.
