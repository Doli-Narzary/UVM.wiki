
## UVM testbench
> Testbench block diagram  
<img src="https://github.com/Doli-Narzary/images/blob/main/trial.png" width="400">


## UVM Macros
> Macros are generally like *identifiers* of code snippets. Instead of repeating the code snippets, you can use macros of that snippet.

UVM objects have macros defined in it :  
- utility macros   
- field macros

### UVM Utility macros
It provides implementation of methods like create method and get_type_name method etc.
```
`uvm_object_utils(TYPE);
```
### UVM Field macros
It provides implementation of methods like copy, compare, print etc.
```
`uvm_object_utils_begin(TYPE)
    `uvm_field_*(FIELD,FLAG)
`uvm_object_utils_end
```
|FLAG|	Description|
|---|---|
|UVM_ALL_ON	|Set all operations on (default)|
|UVM_DEFAULT|	Use the default flag settings|
|UVM_NOCOPY	|Do not copy this field|
|UVM_NOCOMPARE	|Do not compare this field|
|UVM_NOPRINT	|Do not print this field|
|UVM_NODEFPRINT	|Do not print the field if it is the same as its|
|UVM_NOPACK	|Do not pack or unpack this field|
|UVM_PHYSICAL	|Treat as a physical field. Use physical setting in policy class for this field|
|UVM_ABSTRACT	|Treat as an abstract field. Use the abstract setting in the policy class for this field|
|UVM_READONLY	|Do not allow the setting of this field from the set_*_local methods|
|UVM_BIN       | Print/record the field in binary (base-2)|
|UVM_DEC	|Print/record the field in decimal (base-10)|
|UVM_UNSIGNED	|Print/record the field in unsigned decimal (base-10)|
|UVM_OCT	|Print/record the field in octal (base-8)|
|UVM_HEX	|Print/record the field in hexadecimal (base-16)|
|UVM_STRING	|Print/record the field in string format|
|UVM_TIME	|Print/record the field in time format****|