# Function Prototypes

When declaring a function, you specify its storage class, return type, name, and parameters. Some refer to this as the function signature. In C++ it is also called a function prototype.  

In C++, function prototypes belong in header files. Recall that the header file is what gets imported into other source code files so that the compiler can track proper use of functions and other aspects of the included files.  The function prototype only contains the function's signature with no implementation details. The implementation details along with the function signature, define the function. The function definition exists in the source code file (.cpp).  

_Header files example_

add.h

```h
int add(int x, int y);
```

add.cpp

```cpp
#include "add.h"

int add(int x, int y)
{
    return x + y; 
}
```

main.cpp

```cpp
#include <iostream>
#include "add.h"

int main()
{
    std::cout << "The sum of 3 and 4 is " << add(3, 4) << '\n';
    return 0;
}
```

compiler commands

```bash
$ g++ add.cpp main.cpp
```

[Code](https://github.com/learning-lab-cpp/cpp-handbook/tree/master/src/HeaderFiles)