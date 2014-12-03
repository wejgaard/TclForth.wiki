#Applications##

You can distribute TclForth applications as package to load into an existing tcl run time system or as a selfcontained starpack. TclForth itself provides an example.

TclForth applications are starpacks that execute in a Tcl run time system. 

TclForth is a model of an application system.

* console.fth - definition of the Forth console, example of GUI programming with TF
* chess.fth - demo app chess board


Add your source files to the source directory and adapt the load file load.tcl

For distribution store the full source in [starpacks] (http://wiki.tcl.tk/3663).

## Source Files #

Usually a starpack contains every part of the application including the source files. In TclForth the source files are handled externally, as they also serve as system documentation. And let you modify the TclForth system without the hassle of unpacking and repacking the Starpack. Simply restart TclForth.

| File         | Description |
| :----------- | :---------- |
| compiler.tcl | Converts Forth definitions to Tcl procedures |
| forth.fth    | Defines the standard Forth words |
| tk.fth       | A Forth interface to Tk |
| console.fth  | The Forth console |
| tfmain.tcl   | The load file for TclForth |
| chess.fth    | A TclForth example application |

## TclForth Starpack #



## Application Starpack #


