##GUI Toolkit Tk

TclForth contains Tk, the widely used multi-platform  GUI toolkit (Tcl, Perl, Python, Ruby).


##Tk in TclForth

You can pack all of Tk in TclForth Code words. And access Tk directly in Forth.

Example: A listbox that displays the available fonts. 

##Tk Listbox 


###Step by step
We use the tcl/tk syntax, therefore each line starts with tcl (which sends the line to the tcl interpreter).

Let's create the box in a separate window.

	tcl toplevel .l

.l is the internal name. Use it now to add a title.

	tcl wm title .l "The Font Box"

Insert the listbox as a child widget.

	tcl listbox .l.f -listvariable fontlist

The listvariable determines the contents of the listbox. Here it is set to a list of the system fonts.

	tcl set fontlist [font families]

Now arrange the window and widget on the screen (make it visible).

	tcl pack .l.f

pack is one of Tk's three geometry managers. Like everything in Tk it has a large set of attributes that are set to default values. You get a working result at once and can fine-tune later. 

Finally define an event and its callback function (as an action script). 

	tcl bind .l.f <Double-Button-1> {
		%W configure -font [list [%W get [%W curselection]] 12] }

%W delivers the current window's id.

Start fine-tuning: Change the size of the listbox.

	tcl .l.f configure -height 30 -width 60
	
The top window now delimits the box size. Enlarge it to see the full box.

Or make the box fill the top window and change its size accordingly. 

	tcl pack .l.f -expand true -fill both
	
A little more tuning. Insert a little margin on the left.

	tcl .l configure -padx 25

And remove the frame of the listbox
 
	tcl .l.f configure -relief flat


###All together now in a Code word


```
Code FontBox {} 
	toplevel .l -padx 25 
	wm title .l "The Font Box"
	listbox .l.f -listvariable ::fontlist -relief flat -width 30 -height 30 
	pack .l.f  -expand true -fill both
	set ::fontlist [lsort -dictionary [font families]]
	bind .l.f <Double-Button-1> {
		%W configure -font [list [%W get [%W curselection]] 12]}

FontBox

```


##TclForth Listbox

The listbox in postfix notation.

``` 
: TF-FontBox {}
	".t" "toplevel" Widget Top  "-padx 25" Top config
	"The TF-Font Box" Top title
	".t.f" "listbox" Widget Listbox  
	"-expand true -fill both" Listbox pack
	"-listvariable fontlist -relief flat -width 30 -height 30" Listbox config
	"<Double-Button-1> {push %W ; ChangeFont}" Listbox bind

"[font families]" variable fontlist

Code ChangeFont { w -- } $w configure -font [list [$w get [$w curselection]] 12]

TF-FontBox

```

## TclForth widgets

see [tk.fth]()

TF widgets in Capital, Canvas is a TF Widget (creates Tk canvas), canvas is the Tk widget.


##Examples in TclForth 

####Forth console
console.fth

####Chess game

chess.fth. Both Forth colon and Tcl code solutions

COLON
Chessboard drawMan bindBoard
drawChess

CODE
Panel



