#Applications##



You can distribute TclForth applications as a package to load into an existing tcl run time system or as a selfcontained starpack. TclForth itself provides an example.

TclForth itself is a model of an application system.

Add your source files to the source directory and adapt the load file tfmain.tcl

For distribution store the full source in [starpacks] (http://wiki.tcl.tk/3663).

## Source Files #

Usually a starpack contains every part of the application including the source files. In TclForth the source files are handled externally, as they also serve as system documentation. And let us update the TclForth system without the hassle of unpacking and repacking the starpacks. 

| File         | Description |
| :----------- | :---------- |
| compiler.tcl | Converts Forth definitions to Tcl procedures |
| forth.fth    | Defines the standard Forth words |
| tk.fth       | A Forth interface to Tk |
| console.fth  | The Forth console |
| tfmain.tcl   | The load file for TclForth |
| chess.fth    | A TclForth example application |

## TclForth Starpack #

.. in the works ..

## Application Starpack #

.. in the works ..
