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

## Creating a signal and connecting slots
A Hydrosig signal is an object, which can also be (and usually is) a member of a class. We will define the `printRequested` signal as a public member of the `Notifier` class we create. When you create a signal, you have to specify it's signature. A signal can connect to any callable entities with the same signature - in fact, the return type and the types of the arguments must be compatible (not exactly matching), and CV-qualifiers are not important.

The `Notifier` class is as simple as follows:
```c++
#include "hydrosig.h" // For using signals and slots

class Notifier {
public:
    // We can connect the printRequested signal to any callable
    // returning void and expecting no arguments.
    hydrosig::signal<void()> printRequested;  
};
```

Now we can extend our previous code with the new `Notifier` class:
```c++
#include <iostream>
#include "hydrosig.h"

class Printer {
public:
     void printHello() {
          std::cout << "Hello";
     }

     void printWorld() {
          std::cout << " World";
     }
};

class Notifier {
public:
    // We can connect the printRequested signal to any callable
    // returning void and expecting no arguments.
    hydrosig::signal<void()> printRequested;  
};

int main() {
    Printer p;  
    Notifier n;
  
    p.printHello();    // Hello
    p.printWorld();    // World

    return 0;
}
```
Now modify the main function, to handle the printing by using the `Notifier` object. We need to connect the printing functions to the signal inside `n`:

```c++
int main() {
    Printer p;
    Notifier n;

    // Connecting the functions of p to the signal of n
    n.printRequested.connect(&p,&Printer::printHello);
    n.printRequested.connect(&p,&Printer::printWorld);

    return 0;
}
```

The application now displays nothing again. That's because we have to emit the `printRequested` signal in order to activate the now connected slots - printHello() and printWorld().

```c++
int main() {
    Printer p;
    Notifier n;

    // Connecting the functions of p to the signal of n
    n.printRequested.connect(&p,&Printer::printHello);
    n.printRequested.connect(&p,&Printer::printWorld);

    // Emitting the signal
    n.printRequested.emit();

    return 0;
}
```
Now the application correctly displays the text _"Hello World"_.