# Basics
The program starts with the main function. This function is in a class called "Program". To use all basic functions, you have to include two Libraries:
- ProgramBase
- Utilities

## Compile the program
To compile the program you can set these parameters:

- `-f` File(path) which you want to compile
- `-s` ON or OFF for Semicolons
- `-bco` ON or OFF for curly brackets for conditions and loops
- `-bct` ON or OFF for curly brackets for classes and functions
- `-v` C or MODERN for the variable declaration mode

An example to command would be:

`JCSPTranslate -f HelloWorld.jcsp -s OFF -bco OFF -bct ON -v MODERN`