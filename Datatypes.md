#Data Types#

Each data type has a private set of commands. (see [objecttypes](./Objecttypes)). If used without a command the data element delivers its value.


##constant#
Definition: *number* constant *name*

```
ok> 88 constant cc
ok> cc .
88 ok> 
````

##variable#

Definition: *number* variable *name* <br>
Commands: set add incr decr @ !

```
ok> 33 variable Vok> V .33 ok> ok> 44 V set  V .44 ok> V incr  V .45 ok> V decr  V .44 ok> 7 V add  V .51 ok> 
ok> \ and also:ok> 77 V !  V @ .77 ok> 
```

##array###

Tcl provides associative arrays as collections of elements. Each element is a variable with a name and value. The element names may be arbitrary strings that are stored in a hash table. The values are any data type.

Definition: {*name/value pairs*} array *name* <br>
Commands: set incr add print names

```
ok> {1 11 2 22} array Aok> 1 A 2 A + . cr33 ok> "Hello Bob" "Bob" A !ok> A names . cr1 2 Bob ok> "Bob" A . crHello Bob ok> 7 "seven" A !ok> A names . crseven 1 2 Bob ok> 1 A "seven" A * . cr77 ok> ```

##string#

Definition: *text* string *name*<br>
Commands: set index length tolower append print hexdump first 

```
ok> "A Message" string Sok> " for You" S append  S printA Message for Youok> S tolower({a message for you}) ok> S set ok> S printa message for youok> "for" S first(10) ok> 
```
Tcl provides 16 more string commands. Add what you need to the  [objecttype](./Objecttypes).

##list#

Definition: *{list}* list *name*<br>
Commands: index set ! getlist setlist append push pop length clear revert sort join print search last

```
ok> {11 22 33} list Lok> 0 L .11 ok> 44 0 L !  L print{44 22 33}ok> 55 L append  L print{44 22 33 55}ok> L sort  L print{22 33 44 55}ok> {aa bb} 2 L !  L print{22 33 {aa bb} 55}ok> L join  L print{22 33 aa bb 55}ok> "aa" L search .2 ok> L last .55 ok> L revert L print{55 bb aa 33 22}ok> L length .5 ok> 100 L push  L getlist({55 bb aa 33 22 100}) ok> .cr55 bb aa 33 22 100ok> L pop .100 ok> 

```

##file#
Definition: *filename* file *handle*<br>
Commands: open open-w close put get eof

```
Example:  "forth.fth" file f
Use:      f open begin f get .cr f eof until f close
```