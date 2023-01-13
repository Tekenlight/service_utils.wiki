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

* app_info : 