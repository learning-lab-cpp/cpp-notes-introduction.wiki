# Const Objects

Recall that the keyword const was used to indicate that a data type you use in your code is a constant and cannot have its value changed during application runtime. Objects in your code can also make use of the const keyword to indicate that the objects are immutable. Immutable simply means that they cannot change.  

_Code sample_

```cpp
Rectangle mutable_rectangle{3, 4};

Rectangle const immutable_rectangle{3, 4}

int{immutable_rectangle.get_are()}; // Nope
```

_Adding `const`_

```h
class Rectangle
{
    public:
        int get_area() const
        {
            return _width * _height;
        }

    // ...
};
```

```cpp
Rectangle mutable_rectangle{3, 4};

Rectangle const immutable_rectangle{3, 4}

int{immutable_rectangle.get_are()}; // Okay!
```

