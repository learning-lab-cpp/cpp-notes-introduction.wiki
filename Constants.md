# Constants

Similar to a variable, a constant expression is a named memory location for a value used in your application.  The difference is that, as you might expect, a constant expression cannot have its value change in the program during run time.  C++ uses the keyword `const` to indicate that an expression is a constant.  

```cpp
const int i{1};
int const i = 2;
```

[Code](https://github.com/learning-lab-cpp/cpp-handbook/tree/master/src/Constants)  

When you declare a constant in C++, you must assign a literal value to that constant at the same time.  You cannot assign it later in program nor can you change the value in code later.  Also, because the value cannot be changed, you cannot initialize a constant with a variable or any other value that will have its value modified during runtime.  

* Using const correctly improves correctness
    * Saves you from errors of thought
    * Allows optimizations at compile time
* Get const right from the beginning - very hard to add later
* Use const everywhere you can