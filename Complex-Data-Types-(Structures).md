# Structures

Arrays can store multiple pieces of data in one compound data type but recall, the data types must all be of the same type. If that is the case, how might you store multiple pieces of data in one type, where the individual pieces are of different data types? For example, let's say that we want to store information about a coffee bean. We might want to store information about the bean type, its strength, and perhaps which country it originated from. In this case, we could use all strings to store that information but what if the strength was intended to be a number from 1 to 10. In this case, we would want to store two strings and one integer in our coffee bean data type.  

We will use a structure (struct) to store this information. Structures are known as user-defined types. You define the struct by giving it a name and then adding the member data types as in the following example:

```cpp
struct coffeeBean
{
     std::string name;
     std::string country;
     int strength;
};

coffeeBean myBean = {"Strata", "Colombia", 10};

coffeeBean newBean;
newBean.name = "Flora";
newBean.country = "Mexico";
newBean.strength = 9;

std::cout << "Coffee bean " + myBean.name + " is from " + myBean.country + ". It's strength is " << myBean.strength << "." << std::endl;
std::cout << "Coffee bean " + newBean.name + " is from " + newBean.country + ". It's strength is " << newBean.strength << "." << std::endl;

// Output:
// Coffee bean Strata is from Colombia. It's strength is 10.
// Coffee bean Flora is from Mexico. It's strength is 9.
```

[Code](https://github.com/learning-lab-cpp/cpp-handbook/tree/master/src/Structures)