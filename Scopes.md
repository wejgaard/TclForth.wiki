
#Scopes#

##Global Words#

The Tclforth words live in a global namespace. Each word has a unique name. This is the simple Forth solution. It gets rid of a lot of complications. However, you can easily create namespaces in the application. Tcl provides a comprehensive namespace facility, that you can add to TclForth.


##Global Variables#

The defined objecttypes are global. Global variables are correctly adressed in definitions. [Tcl procs use a *global* keyword to import global variables. This is not needed in TclForth]

##Local Variables ###

Local variables are also handled as objecttypes. Initially a local has the type variable, thus the messages and methods of a variable apply to a local. The variable can be cast to a different type.

Example:

```
 : PrintLength   ( mystring -- )
    cast mystring string
    mystring length .cr
```