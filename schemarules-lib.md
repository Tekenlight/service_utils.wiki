### Schemarules Library functions
validate_map.run is the function which validate the xml.

Below is given sample validation xml file :- 
> val/order_val.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<ns:app_info xmlns:ns="http://evpoco.tekenlight.org/message_rules">
    <rule_set package="biop.subscriber.val.order_validations" rule_set_name="rule_set_1">
        <rule type = "independent" ref_element = "seller_org_id">
            <validation package="biop.subscriber.common_validations"
                method="valid_partners" argument_type="scalar" argument="obj.order_header.buyer_org_id" 
                addnl_argument="obj.order_header.seller_org_id"/>
        </rule>
    </rule_set>
    <rule_set package="biop.subscriber.val.order_validations" rule_set_name="rule_set_2">
        <rule type="independent" ref_element="order_id">
            <assertion>(obj.order_header.order_id ~= nil)</assertion>
            <error_def>
                <error_code>ELEMENT_MANDATORY</error_code>
            </error_def>
        </rule>
    </rule_set>
    <mappings/>
</ns:app_info>

```
The user can call any set of rules by it's rule_set_name in any service.

```
local validations = require("biop.subscriber.val.order_validations");

local validate = function(self, context, order)
    return validations.rule_set_1(context, order)
end

```
To read more about context [click here](https://github.com/Tekenlight/service_utils/wiki/user-Context)

* There can be three ways to write rules in a validation xml file inside any rule set : 
  * Importing a method from a lua file which has accepts query parameters and return true or false for validation.(for e.g. the rule in rule_set_1)
  * Writing validation in the xml file itself with the help of assertion tag and error_code tag.(for e.g. the rule in rule_set_2)
  * Importing method from same or another package.

Each element and attribute is briefly defined below : 

* **app_info** : app_info is the root element in the xml that holds all the rule_sets.
* **rule_set** : rule_set as the name suggests is the set of rule elements. It has two attributes : 
  * rule_set_name : It is the name given by the user to the whole rule_set, so when calling a rule_set user calls it by rule_set_name.
  * package : A typical package is like 
```    
   <product>.<package>.<validation_directory>.<target_filename>
   for example : 
   (biop.registrar.val.user_validations)
   So, the validation lua file will be created as biop/registrar/val/user_validations.lua
```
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
* **assertion** : These are the elements to check a condition in the validation xml itself. For example : 
```
   <assertion>(obj.id == nil)<assertion>
```

* **error_def** : This element is used to give error messages. There are two ways to return error messages using following elements :
  * error_message : In this element user can directly give the error message inside the element.
  * error_code : Using this method one has to give literal_id of the error message. This key value pair of error_id and error_message is saved  in a lua file.