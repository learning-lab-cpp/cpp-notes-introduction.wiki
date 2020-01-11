A `while` loop enables you to execute a block of code while a given condition is **true**. For example, you can use a `while` loop to process user input until the user indicates that they have no more data to enter. The loop can continue to prompt the user until they decide to end the interaction by entering a sentinel value. The sentinel value is responsible for ending the loop.

The following code example shows how to use a `while` loop.

_while Loop_

```cpp
int main()
{
    std::string response;
    std::cout << "Enter menu choise:" << std::endl << "More" << std::endl << "Quit" << std::endl;
    std::cin >> response;

    while (response != "Quit")
    {
        // Code to execute if Quit is not entered
        std::cout << "Additional information." << std::endl;
        // Prompt user again with menu choices until Quit is entered
        std::cout << "Enter menu choise:" << std::endl << "More" << std::endl << "Quit" << std::endl;
        std::cin >> response;
    }
}
```

It's imperative to include the prompt again, inside the loop braces. Failure to put this into the loop body will result in an infinite loop because the sentinel value can never be changed.  

[Code](https://github.com/learning-lab-cpp/cpp-handbook/tree/master/src/whileLoops)