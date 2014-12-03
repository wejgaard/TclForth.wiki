#Implementation / Engine

##Inner Interpreter#

TclForth provides a simple solution for the threading of Forth code and the appropriate inner interpreter: 

We pass the job to Tcl. The inner interpreter of Tcl is also the inner interpreter of Forth.

Colon words are procs that call Forth procs. The Forth proc is defined by calls to Forth (colon and code) procs.

##TclWiki#

I have described the internals of TclForth in a [TclWiki](http://wiki.tcl.tk/37199) page.