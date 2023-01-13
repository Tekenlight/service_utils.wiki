### Schemarules Library functions
validate_map.run is the function which validate the xml.
The element tags, attributes and namespaces that are permissable in schemarules and their possible values are as follows : 
|Elements |Child elements  | Atrributes   |
|---|---|---|
|app_info|rule_set(unbounded), mapping|N/A|
|rule_set|rule(unbounded)|package*, rule_set_name*|
|rule|validation,error_def, assertion|type(dependent/independent)*, ref_element|
|validation|N/A|condition, ae_condition(for array), package*, method*, argument_type(scalar/array)*, argument*, addnl_argument|
|assertion|condition|N/A|
|error_def|error_message,error_code|N/A|
|error_message|N/A|N/A|
|error_code(for error message corresponding to a literal id)|N/A|N/A|

The attributes marked * are mandatory.

Each element and attribute is briefly defined below : 

* app_info : app_info is the root element in the xml that holds all the rule_sets.
* rule_set : rule_set as the name suggests is the set of rule elements. It has two attributes : 
  * package : A typical package is like 
    
    >
    >
    > <product><package><validation_directory><target_filename>\
    > for example : \
    > (biop.registrar.val.user_validations)\
    > So, the validation lua file will be created as biop/registrar/val/user_validations.lua
  * rule_set_name : It is the name given by the user to the whole rule_set, so when calling a rule_set user calls it by rule_set_name.
* rule : 