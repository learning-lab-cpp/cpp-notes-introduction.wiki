# Encapsulation and Constructors

Often considered the first pillar of object-oriented programming, encapsulation can be used to describe the accessibility of the members belonging to a class. C++ provides access modifiers and properties to help implement encapsulation in your classes. While some consider this accessibility configuration to be the only aspect of encapsulation, others also define encapsulation as the act of including all data and behavior required of the class, within the class definition.  

We use encapsulation to prevent changing the member variables directly. This is considered a poor practice because it presents the opportunity for potentially incorrect values to be assigned to these member variables. This can result in unexpected behavior or more serious problems with your executing code. It also helps with debugging of your code.  

**Constructor**  
* Always has the same name as the class
* Does not return anything
* Use `:` syntax to initialize member variables

```cpp
// syntax 1
Rectangle(int initial_width, int initial_height)
    : _width{initial_width}, _height{initial_height}
{ }

//syntax 2
Rectangle(int initial_width, int initial_height)
{
    this -> _width = initial_width;
    this -> _height = initial_height;
}
```

_Code sample_

Rectangle.h

```cpp
#pragma once

class Rectangle
{
    public:
        // Constructors
        Rectangle();
        Rectangle(int initial_width, int initial_height);
        Rectangle(int initial_id, int initial_width, int initial_height);

        // Setters
        void set_id(int initial_id);
        void set_width(int initial_width);
        void set_height(int initial_height);

        // Getters
        int get_id();
        int get_width();
        int get_height();
        int get_area();

        // Other functions
        void resize(int new_width, int new_height);
        void display();
        
    private:
        int _id;
        int _width;
        int _height;
};
```

Rectangle.cpp

```cpp
#include <iostream>
#include "Rectangle.h"

// Constructors

// syntax 1
Rectangle::Rectangle()
    : _id{}, _width{}, _height{}
{ }

Rectangle::Rectangle(int initial_width, int initial_height)
    : _id{}, _width{initial_width}, _height{initial_height}
{ }

Rectangle::Rectangle(int initial_id, int initial_width, int initial_height)
    : _id{initial_id}, _width{initial_width}, _height{initial_height}
{ }

// syntax 2
/*
Rectangle::Rectangle()
{
    this -> _id = {};
    this -> _width = {};
    this -> _height = {};
}

Rectangle::Rectangle(int initial_width, int initial_height)
{
    this -> _id = {};
    this -> _width = initial_width;
    this -> _height = initial_height;
}

Rectangle::Rectangle(int initial_id, int initial_width, int initial_height)
{
    this -> _id = initial_id;
    this -> _width = initial_width;
    this -> _height = initial_height;
}
*/

// Setters
void Rectangle::set_id(int initial_id)
{
    this -> _id = initial_id;
}

void Rectangle::set_width(int initial_width)
{
    this -> _width = initial_width;
}

void Rectangle::set_height(int initial_height)
{
    this -> _height = initial_height;
}

// Getters
int Rectangle::get_width()
{
    return this -> _width;
}

int Rectangle::get_height()
{
    return this -> _height;
}

// Other functions
int Rectangle::get_area()
{
    return this -> _width * this -> _height;
}

void Rectangle::resize(int new_width, int new_height)
{
    this -> _width = new_width;
    this -> _height = new_height;
}

void Rectangle::display()
{
    std::cout << "\nClass id: " << this -> _id << '\n';
    std::cout << "Width: " << this -> _width << "; Height: " << this -> _height << '\n'; 
}
```

main.cpp

```cpp
#include "Rectangle.h"

int main()
{
    Rectangle rectangle_1;
    rectangle_1.display();
    // Output:
    // Class id: 0
    // Width: 0; Height: 0

    Rectangle rectangle_2{};
    rectangle_2.display();
    // Output:
    // Class id: 0
    // Width: 0; Height: 0

    Rectangle rectangle_3{100, 200};
    rectangle_3.display();
    // Output:
    // Class id: 0
    // Width: 100; Height: 200

    Rectangle rectangle_4{1, 300, 400};
    rectangle_4.display();
    // Output:
    // Class id: 1
    // Width: 300; Height: 400 

    return 0;
}
```

compiler command

```bash
$ g++ Rectangle.cpp main.cpp
```

[Code](https://github.com/learning-lab-cpp/cpp-handbook/tree/master/src/Encapsulation)