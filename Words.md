#TclForth Words#

The source files of TclForth also serve as documentation of the system. You have everything available: name, use and definition. Have a look.


###System Words#

* [forth.fth](https://github.com/wolfwejgaard/tclforth/blob/master/source/forth.fth) - Forth system words

* [tk.fth](https://github.com/wolfwejgaard/tclforth/blob/master/source/tk.fth) - graphics words


###Example Applications#

* [console.fth](https://github.com/wolfwejgaard/tclforth/blob/master/source/console.fth) - The Forth console

* [chess.fth](https://github.com/wolfwejgaard/tclforth/blob/master/source/chess.fth) - A chess game


###Dictionary###

For a quick overview, these are the loaded words in Version 0.55:

{!= !s "" % ( * + +loop - ." .. .cr .s / 0< 0= 0> 1+ 1- 2/ 3swap 4swap 5swap 6swap ; < <= <> = == > >= A Canvas ClearConsole ClearStack CodeWindow Console ConsoleMenu ConsoleWindows ErrorMsg EvalLine FileMenu ForthConsole GetLine GetWords HelpMenu HideStack HideTclConsole I ImportForth ImportTcl ItemGet ItemPut J K L LoadLine Menu Menubar NextComline PrevComline S SaveComline SetupMenu ShowComline ShowCompCode ShowStack ShowWords Title Widget [ \ ] abs again alias and array ascii asciiOf begin break case cast catch char comhistory comindex comstart constant cr createPoly depth do doafter drop dup else emit end end-code endcase endchar endof error" exit fMenu file foreach hMenu if int leave list loop max min mod name names nip not of okprompt openURL or over printforth repeat return rot sMenu sgn sleep space spaces split sqrt string swap tcleval then times tolower unlist until update uppercase? variable wait while windowExists withStack { {}}