# Introduction to Functions

Functions are a component of a programming language that permit you to break down the behavior of an application into discreet pieces of functionality, hence the name function. A function is essentially a block of C++ code that you give a name and then call from other locations in your application, when you want the computer to perform the instructions contained in that function.  

You create a function by defining it. The function definition may contain a return type, a function name, parameters to accept incoming arguments, and finally a body which contains the code that will execute as part of that function.  Functions may or may not return a value back to the caller and they may or may not accept arguments passed in to the function.  

When you move into more advanced C++ programming, you can also overload functions. This refers to the practice of using the same function name to refer to multiple functions that perform different actions. Why would you do this? Consider a simple scenario where you want to perform addition on some values so you create a function called Sum(). You could overload Sum() by creating variants such as:  

```cpp
int Sum(int x, int y)
{
     return x + y;
}

int Sum(int x, int y, int z)
{
     return x + y + z;
}
```

The compiler will know which function to call, based on the number of arguments passed in.
