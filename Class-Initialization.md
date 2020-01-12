# Class Initialization

Initialization is an important part of working with your classes in C++. Even when using intrinsic data types, if you do not initialize the variable for that type and you access it in your code, you will end up with whatever values are stored in the memory location that the variable refers to.  This is something you want to avoid doing. You should always initialize your types in C++.  

C++ offers a couple of options for initializing your classes. You can initialize the member variables by using the dot operator and setting the values explicitly or you can include a constructor in your class that is responsible for initialization the member variables.  

_Initialization_

```cpp
{
    Rectangle rectangle_a;
    Rectangle rectangle_b{} // _width = 0; height = 0
    Rectangle rectangle_c{1, 2} // _width = 1; _height = 2

    Rectangle rectangle_d{};
    rectangle_d._weight = 3;
    rectangle_d._height = 4;
}
```

**Constructor**  
* Always has the same name as the class
* Does not return anything
* Use `:` syntax to initialize member variables

```cpp
Rectangle(): _width{1}, _height{1}
{}
```

[Code](https://github.com/learning-lab-cpp/cpp-handbook/tree/master/src/ClassDemo)
