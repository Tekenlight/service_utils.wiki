### Schemarules Library functions
validate_map.run is the function which validate the xml.
The element tags, attributes and namespaces that are permissable in schemarules and their possible values are as follows : 
|Elements |Child elements  | Atrributes   |
|---|---|---|
|app_info|rule_set(unbounded), mapping|N/A|
|rule_set|rule(unbounded)|package*, rule_set_name*|
|rule|validation,error_def, assertion|type*, ref_element|
|validation|N/A|condition, ae_condition, package*, method*, argument_type(scalar/array)*, argument*, addnl_argument|
|assertion|condition|N/A|
|error_def|error_message,error_code|N/A|
|error_message|N/A|N/A|
|error_code(for error message corresponding to a literal id)|N/A|N/A|

The attributes marked * are mandatory.

Each element and attribute is briefly defined below : 

* **app_info** : app_info is the root element in the xml that holds all the rule_sets.
* **rule_set** : rule_set as the name suggests is the set of rule elements. It has two attributes : 
  * package : A typical package is like 
    
    > <product><package><validation_directory><target_filename>\
    > for example : \
    > (biop.registrar.val.user_validations)\
    > So, the validation lua file will be created as biop/registrar/val/user_validations.lua

  * rule_set_name : It is the name given by the user to the whole rule_set, so when calling a rule_set user calls it by rule_set_name.
* **rule** : A rule is the check that is applicable on a scalar value ones or can recursively check set of values in an array object.
  * type : There are two values possible dependent/independent, depending upon the fact if the rule is dependent on other rules or not.
  * ref_element : referred element for the rule
* **validation** : This tag is used to refer an external method written in lua and pass arguments to check a particular condition.
  * condition : If the condition is true then only validation check will execute.
  * ae_condition : It is same as the condition. The only difference is it expects the argument to be an array so it can recursively check the condition for each array item.
  * method : The external method to which the validation is referring to.
  * package : same as the package above(in case of external method writtern in lua, user  can refer to the file).
  * argument_type : There are two values possible scalar and array. Based on this only ae_condition or condition works.
  * argument and addnl argument : These are the parameters to the method being called.
* **assertion** : These are the elements to check a condition in the validation xml itself.
    
    > for example \
    > \<assertion\>(obj.id == nil)\<\/assertion\>

* **error_def** : This element is used to give error messages. There are two ways to return error messages using following elements :
  * error_message : In this element user can directly give the error message inside the element.
  * error_code : Using this method one has to give literal_id of the error message. This key value pair of error_id and error_message is saved  in a lua file.