Welcome to the StackLang wiki!

The following is a documentation of StackLang.

To create and run a program, use Download -> Extract ZIP -> Edit code.stkl to hold the desired program -> Run main.py

DOCUMENTATION:

A program in StackLang consists of a set of code lines, separated by semicolons. The interpreter mostly ignores whitespace. Each line of code contains a short string of characters describing the command, and for some commands, it also includes some data later in the line to use with the command. Any other information in the line is ignored. The program has most commands manipulate a built-in data structure - the stack. The following is a list of the valid commands and what they do:

`push` - expects a number later in the line, pushes that number (in binary) to the top of the stack.

`pop` - deletes the top item on the stack

`concat` - removes the second-to-top item on the stack, attaching it to the beginning of the top item, and dropping the top item to "fill the space"

`copy` - copies the top value of the stack and pushes it

`swap` - swaps the top two values on the stack

`exec` - converts the item on the top of the stack to a string of characters (assuming 8-bit ASCII encoding) and interprets it as another program in StackLang, but sharing the stack and returning to the main program after finishing. It would be hypothetically possible to include an `exec` statement within the encoding on the top of the stack, allowing recursion.

`input` - prompts the user for keyboard input and converts it into 8-bit ASCII binary, pushing it onto the top of the stack.

`output` - converts the item on the top of the stack to a string of characters (assuming 8-bit ASCII encoding) and outputs that string. It does NOT delete the top item of the stack.

`flip` - moves all items in the stack to "inverse" positions - flipping the stack.

`//` - has the interpreter ignore the rest of the line of code, effectively allowing comments. It does still need a semicolon at the end, unless it is at the end of the program.

The file oldCode.txt contains a program for experimenting with data transfer.