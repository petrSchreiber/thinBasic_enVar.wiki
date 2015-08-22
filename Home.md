You can use this module to manage your process level environment variables.

## Examples of usage
The usage is very straightforward - no objects, no complex types, just a bunch of easy commands:
    `enVar_Set "MyVariable", "MyValue"` ' -- Sets value of MyVariable to MyValue
    enVar_Get "MyVariable" ' -- Retrieves the value of given variable
    enVar_List ' -- Returns comma separated list of environment variables
    enVar_List(";") ' -- Returns list of environment variables, separated by user specified string
    enVar_Remove "MyVariable" ' -- Erases the specified variable
    enVar_Exists "MyVariable" ' -- Returns non-zero value in case the variable does exist