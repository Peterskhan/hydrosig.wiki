This article covers the most basic uses of signal-slot systems in general, demonstrated in the context of Hydrosig. Syntactical differencies from other implementations are present, but the idea behind them is the same. In the Hello World example, you will learn how to create signals, how to encapsulate them inside your classes, how to connect clients and how to emit your signals. In the Database example, you will learn how to block your signals and disconnect their slots.

## Connecting and emitting signals (Hello World)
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

A Hydrosig signal is an object, which can also be (and usually is) a member of a class. We will define the `printRequested` signal as a public member of the `Notifier` class we create. When you create a signal, you have to specify it's signature. A signal can connect to any callable entities with the same signature - in fact, the return type and the types of the arguments must be compatible (not exactly matching), and CV-qualifiers are not important.

The `Notifier` class is as simple as follows:

```c++
#include "hydrosig.h" // For using signals and slots

class Notifier {
public:
    // We can connect the printRequested signal to any callable
    // returning void and expecting no arguments.
    hydrosig::signal<void()> printRequested;  

    // Notifier function
    void notify() {
        printRequested.emit();
    }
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

    // Notifier function
    void notify() {
        printRequested.emit();
    }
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
    n.notify();

    return 0;
}
```

Now the application correctly displays the text _"Hello World"_.

## Blocking and disconnecting signals (Database)
Established signal-slot connections can be either temporarily _blocked_, or permanently _disconnected_. In this section, you will learn how to block your signals, and disconnect slots from them. We will use an imaginary database that is storing person-names, and a website with which the users can add new persons to the database. The website will notify the database when a new addition request arrives. The website will be blocked while it is under maintenance, and later it will be replaced with a new one (disconnected from the database).

Database:

```c++
class Database {
private:
    // We store the persons in a vector
    std::vector<std::string> persons;

public:
    // Adding a new person to the database
    void addPerson(std::string name) {
        persons.push_back(name);
    }

    // Printing the names in the database
    void print() const {
        for(int i = 0; i < persons.size(); i++) {
            std::cout << persons[i] << std::endl;
        }
    }
};
```

Website:

```c++
class Website {
public:
    // Signal that is emitted upon receiving a request
    hydrosig::signal<void(std::string)> AddRequested;

    // Requesting an addition
    void request(std::string name) {
        AddRequested.emit(name);
    }

    // Doing maintenance
    void doMaintenance() {
        AddRequested.block();
    }

    // Finishing maintenance
    void finishMaintenance() {
        AddRequested.unblock();
    }
};
```

After we are done creating our example classes, we can now focus on establishing and managing signal-slot connections. First, we create the database, and the website. The future replacement website will also be created. Then we connect our signals to the appropriate slots, and start adding persons through the website's interface. We check how the maintenance affects our requests, and what happens when we disconnect and replace the original site. The main function now looks like that:

```c++
int main()
{
    Database d;
    Website w;
    Website w2;

    // Properly connected
    w.AddRequested.connect(&d,&Database::addPerson);
    w.request("Alice");
    w.request("Bob");

    // Maintenance (blocking the signal)
    w.doMaintenance();
    w.request("Charlie");
    w.request("Dave");

    // Maintenance finished (unblocking the signal)
    w.finishMaintenance();
    w.request("Edward");
    w.request("Frank");

    // Website replaced
    w.AddRequested.disconnect(&d, &Database::addPerson);
    w2.AddRequested.connect(&d, &Database::addPerson);
    w.request("George");
    w.request("Hank");

    d.print();

    return 0;
}
```

If we examine what the application prints, we can find that Alice, Bob, Edward and Frank have been added to the database; Charlie, Dave, George and Hank have not. What happened? Alice and Bob have sent their request normally, while the site was up and ready. Charlie and Dave have sent requests through the website while it was under maintenance (ie. the signal was blocked), so the Database didn't even got their requests. Edward and Frank has been added, because their requests arrived when the maintenance has been already finished (ie. the signal was unblocked). George and Hank has not been added because they have sent their requests through  the already disconnected website (altough if they would have used `w2` they would have been added).

## Read more
Now you know the basics of creating signals, embedding them into your classes; establishing, blocking and disconnecting signal-slot connections. Hydrosig offers more advanced features for connection management, you can read about. If you want to continue learning, the following articles will provide great help to you:
- [Tutorials](Tutorials)
- [Examples](Examples)
- [Component overview](Component-overview)
- [API Reference](API-Reference)