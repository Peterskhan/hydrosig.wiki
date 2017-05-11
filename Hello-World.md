This covers the most basics of using signal-slot systems in general, demonstrated in the context of Hydrosig. Syntactical differencies are present from other implementations, but the idea behind it is the same. In this page you will learn how to create signals, how to encapsulate them inside your classes, how to connect and disconnect clients and how to emit your signals. This _Hello World_ example demonstrates these concepts.

## Preparations
Let's suppose that you want to display the text _"Hello World"_ in your application, using signals and slots. You begin with a basic main function:
```c++
int main() {

    return 0;
}
```
We create a new class called `Printer` which will handle the actual printing of our text. The word _"Hello"_ and _"World"_ are printed in two separate functions, so we can demonstrate handling multiple slots. Our example is extended like this:
```c++
#include <iostream>

class Printer {
public:
     void printHello() {
          std::cout << "Hello";
     }

     void printWorld() {
          std::cout << " World";
     }
};

int main() {
    Printer p;    
    p.printHello();    // Hello
    p.printWorld();    // World

    return 0;
}
```
This code does the trick, but we have not used any signals or slots here. Let's modify the code by creating a signal, and connecting the two printing functions to it. We define the signal in a new class called `Notifier` which will notify the `Printer` when it's `notify()` function is called. We need to create a signal in `Notifier` and connect the two functions of `Printer` to it.