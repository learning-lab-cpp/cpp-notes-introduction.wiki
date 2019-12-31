# Compilation Process
## Preprocessor
- Takes yout C++ source code and evaluates preprocessor directives.
- Produces a preprocessed source file (but usually is just part of compiler).

## Compiler
- Takes preprocessed source code, compiles into object files.
- Checks that your code conforms to all syntax and semantic rules (e.g., no type errors).
- Accepts promises from the code about things defined in other source files.

## Linker
- Takes object files, links them into an executable program.
- Ensures that all of the promises to the compiler are kept.

# Compilation and Debug Commands

```bash
# compile source file
$ g++ -g -Wall main.cpp

# run executable file
$ ./a.exe

# launch debuger
$ gdb a.exe

# list code
$ list

# set a breakpoint at line 1
$ b 1

# run programm
$ r

# go next
$ n

# print value
$ print var

# quit
$ q
```