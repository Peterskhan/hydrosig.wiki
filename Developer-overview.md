# Table of content
- [What is this wiki?](#what-is-this-wiki)
- [Establishing connections](#establishing-connections)
    - [Calling connect](#calling-connect)
    - [Creating functors](#creating-functors)
    - [Creating slots](#creating-slots)
    - [Internal callbacks](#internal-callbacks)
    - [Connection objects](#connection-objects)
- [Emitting signals](#emitting-signals)
    - [Normal emission](#normal-emission)
    - [Collected emission](#collected-emission)
- [Blocking mechanism](#blocking-mechanism)
    - [Blocking signals](#blocking-signals)
    - [Blocking slots](#blocking-slots)
- [Terminating connections](#terminating-connections)
    - [Using connecting signature](#using-connecting-signature)
    - [Using connection objects](#using-connection-objects)

***

# What is this wiki?
This is an overview, intended to describe how the Hydrosig library works behind the scenes.
Each module of the library has a dedicated wiki-page, which explains how these individual
parts are implemented, showing code samples from the actual source files. This page summarizes 
how these components work together, to provide the signal-slot mechanism's functionality.

For further details on each component, see their dedicated wiki pages:
*** These pages are not yet populated, but I'm working on it. ***
- [Trackable](https://github.com/Peterskhan/hydrosig/wiki/Trackable)
- [Functors](https://github.com/Peterskhan/hydrosig/wiki/Functors)
- [Make_funs](https://github.com/Peterskhan/hydrosig/wiki/Make_funs)
- [Slots](https://github.com/Peterskhan/hydrosig/wiki/Slots)
- [Signals](https://github.com/Peterskhan/hydrosig/wiki/Signals)
- [Connections](https://github.com/Peterskhan/hydrosig/wiki/Connections)
- [Wrappers](https://github.com/Peterskhan/hydrosig/wiki/Wrappers)

***

# Establishing connections
The main purpose of the Hydrosig library, is to provide a signal-slot mechanism to the programmer.
In Hydrosig, signals are objects (unlike for example in Qt, which uses functions as signals).
These signal objects maintain established connections between different objects in your code.
Let's break down the whole connection procedure.

1. The signal's **connect()** method is called
2. A **functor** is created to encapsulate the callable
3. A **slot** is created to form a logical layer over the functor
4. **Internal callbacks** are installed (optional)
5. A **connection object** is returned, forming a handle to the slot 

Now let's discuss each of these five steps one-by-one.
## Calling connect()
When you call a signal's connect() method, you most provide the callable
you wish to connect to the signal. It can be a normal function, a class 
member function, a lambda expression, an std::function or any functor-like
object. If you connect to a class member function, you also have to provide
an object that will execute it.

First, let's make some callables:
```c++
int meaningOfLife() { 
    return 42; 
}

class Human {
public:
    int howOldAreYou() const { 
        return 42; 
    }
    int operator()() {
        // ... Code to invent the Internet ...
        return 42;
    }
};
```

Once you have something to connect, declare your signal with the appropriate signature, and call the it's _connect()_ method.

```c++
Human developer;
hydrosig::signal<int()> mySignal;

// Connecting normal function
mySignal.connect(meaningOfLife);
// Connecting member method
mySignal.connect(&developer, Human::howOldAreYou);
// Connecting lambda
mySignal.connect([](){ return 42; } );
// Connecting custom functor
mySignal.connect(developer);
```

The signal will then attempt to create a functor to encapsulate the callable
provided by the connect() method's parameters. A call to the appropriate make_fun()
will be executed, and the returned functor then will be wrapped by a freshly allocated
slot. Then this slot will be added to the signal's slot-list, and the connection is
established. If you connect to an object derived from _trackable_, internal callbacks
for automatic disconnection will be also installed.

This procedure can fail at some points:
- Functor creation
- Slot creation
- Slot addition to the signal
- Internal callback installation (optional)

If the functor can not be created (due to memory allocation problems, as functors are allocated 
on the heap) it will not cause immediate problems, the called make_fun() simply returns a nullptr. 
If slot creation fails (same memory issues can occur) it will cause a connection_failure exception 
to be thrown. The same exception is thrown, if the created slot can not be added to the internal
slot-list, or if at connecting to trackable objects, the installation of [callbacks](#internal-callbacks) 
for automatic disconnection fails.

Calling connect() is exception safe, if at any point an exception is thrown, the
signal will be in the state it was before the call (strong guarantee).

## Creating functors
Functors are created by calling the appropriate 
[make_fun()](https://github.com/Peterskhan/hydrosig/wiki/Make_funs) function. This function has 
several templated overloads, the implementation always will choose the appropriate version, depending
on the provided arguments. Functors for callables of each different argument counts have abstract
base classes defining the function call operator as pure virtual. It is then implemented in each
of the derived classes for different types of callables of the same argument count. The created
functors (due to the polymorphic behaviour) are allocated on the heap. If the allocation process
fails, the called make_fun() returns a nullptr. Functors are activated via the function call
operator, declared in the appropriate _functor_base_ class. Created functors must be manually
deleted, but deletion is automatically handled in the slots encapsulating them.

Again, let's make something to create functors from:

```c++
void sayHello() {
    std::cout << "Hello, my name is... Uhm, dunno...";
}

class Programmer {
public:
    void sayHello() {
        std::cout << "Hello, my name is Peter!";
    }
}
```

Then create the functors by calling _make_fun()_:

```c++
Programmer peter;
// Functor from normal function
auto functor1 = hydrosig::make_fun(sayHello);
// Functor from member method
auto functor2 = hydrosig::make_fun(&peter, Programmer::sayHello);
// Functor from any callable object
auto functor3 = hydrosig::make_fun([](){ std::cout << "Welcome to Lambdaland!"; } );
```

If the functor creation was succesful, you can use the returned pointers to activate your functors:

```c++
// Pointers to the functors are returned,
// you need to dereference them...
(*functor1)();   // Hello, my name is... Uhm, dunno...
(*functor2)();   // Hello, my name is Peter!
(*functor3)();   // Welcome to Lambdaland!
```

As the functors were dynamically allocated on the heap, you must make sure to delete them, and give the
memory back to the system:

```c++
// Dont forget to delete them afterwards!
delete functor1;
delete functor2;
delete functor3;
```

For further details, see [Functors](https://github.com/Peterskhan/hydrosig/wiki/Functors).

## Creating slots
Slots are internal types used in Hydrosig, and are meant to provide a logical layer over the
functors they encapsulate, and represent an established signal-slot connection. They internally
store a functor object (trough a pointer to a polymorphic base class). Slots are responsible for
the lifetime of the encapsulated functor, optionally handling automatic disconnection if necessary,
and the [blocking]() mechanism. Slots are also allocated on the heap,
their lifetime managed by the signal which creates them. Normally slots are unaccessible for user
code, due to their sensitive nature within the library (object lifetime management, installed callbacks,
etc.), altough in certain situations you have to manipulate them individually. For this purpose, you can
use [connection objects](#connection-objects) returned from the signal's connect() method.

Some test function:

```c++
void printNumbers(int a, int b) {
    std::cout << a << " - " << b << std::endl;
}
```

Then you can create the slot by providing a pointer to the encapsulated functor:

```c++
// Creating the slot
hydrosig::slot_2<void(int,int)> mySlot(hydrosig::make_fun(printNumbers));
```

The created slot now can be used as follows:

```c++
// Activating the slot
mySlot.activate(20,17);

// Blocking the slot
mySlot.block();

// etc.
```

For further details, see: [Slots](https://github.com/Peterskhan/hydrosig/wiki/Slots).

## Internal callbacks
In Hydrosig, the signal-slot mechanism is implemented by using callbacks. This form of inter-object 
communication is fast (some overhead is necessary, because of the logical layers over the plain
callback mechanism), but opens up some space for errors. In certain situations, the objects participating
in a signal-slot connection can be destroyed at an unexpected time, with or without the programmer's notice.
With one of the participating object's destroyed, the connection can not be maintained anymore. This problem
could be solved, if the objects would be able to notify the other participants about their destruction. In
Hydrosig, this kind of automatic notifications are supported. 

This snippet will illustrate when can you encounter problems without automatic disconnection. I'll use some
of the code written earlier in this section:
```c++
Human* peter = new Human();
hydrosig::signal<int()> mySignal;

// Connecting to the object
mySignal.connect(peter, Human::howOldAreYou);

// Emitting the signal
mySignal.emit();

// Deleting the object (poor me...)
delete peter;
```

Nothing wrong here, until you try to emit `mySignal` again:

```c++
mySignal.emit();

// What happens now?
// The signal activates it's slot,
// the slot activates it's functor,
// then the functor calls...
// Well the functor references deleted 
// memory, and the application crashes.

// A short line of code would erase the problem, if
// placed before the second emission:
mySignal.disconnect(peter, Human::howOldAreYou);
```

If the signal object is destroyed, it will automatically delete all of it's slots. Deleted slots can optionally 
notify objects connected to them. In order to be able to receive these notifications from slots, the connected 
object must be derived from the base class [trackable](https://github.com/Peterskhan/hydrosig/wiki/Trackable). 
Connections can be terminated the other way around. If your object needs to automatically terminate all signal-slot connection upon destruction, derive it from _trackable_, and the necessary callbacks will be automatically installed. 
If an object derived from _trackable_ is destroyed, it will first notify the slot it is connected to. Then the slot 
will delete it's internal functor, and ask the signal to delete it from the slot-list. Signals and slots are derived 
from _trackable_ themselves.

Let's see how can you fix the `Human` class:

```c++
class SmartHuman : public hydrosig::trackable {
public:
    int howOldAreYou() {
        return 42;
    }
};
```

Then you can use `SmartHuman` as you would think:

```c++
SmartHuman* peter = new SmartHuman();
hydrosig::signal<int()> mySignal;

// Connecting the smart object
mySignal.connect(peter,SmartHuman::howOldAreYou);

// Delete the object (why me again??? -.- )
delete peter;

// It's okay now
mySignal.emit();
```

If you keep in mind to make use of the _trackable_ base class, you mostly don't have to take care of manual 
disconnection. Otherwise, make sure to always disconnect established connections before either the signal or the
connected object is destroyed.

For further details, see: [Trackable](https://github.com/Peterskhan/hydrosig/wiki/Trackable).

## Connection objects
 
In signal-slot systems, specific connections are mostly unnecessary to be maintained individually. When you connect
to an object's method, or a global function, and you need to activate it without involving the signal, you can 
simply call the desired function directly. If you need to disconnect the connection, you can call disconnect() on 
the signal with the same parameters, you called connect() with. If you need the blocking mechanism, you mostly want
to block the whole signal, not just a specific slot. Altough in certain situations, you may need to operate on specific individual connections. For example, how do you disconnect a slot created from an anonymous function, like a lambda expression? What about a custom functor or an std::function? What if for some reason you really want to block only a specific connection?

Let me show you an example:

```c++
hydrosig::signal<void()> mySignal;
mySignal.connect([](){ /* Code that unlimits your credit-card... */ } );
mySignal.connect([](){ /* Code that erases your hard-drive... */ } );

// Now how do you disconnect the bad one?

// Oops... 
// Nevermind, I'll buy a new hard-drive ;)
mySignal.emit();
```

When you call a signal's connect() method, if the connection is succesfully established (no exceptions are thrown),
you can use the returned [connection object](https://github.com/Peterskhan/hydrosig/wiki/Connections). Connection
objects are handles to the internal slot that is created within the signal. Using this wrapper class around slots
is necessary, as slots are sensitive internal components within the library, and are dynamically allocated. If someone
could accidentally delete them, or modify them it could cause the whole application the crash or malfunction. The
connection object allows you to access the represented slot's whole public interface. You can use them to manually
block the slot, or activate it (activation may be necessary if the slot operates on a lambda-expression).
Connections are also able to uniquely identify their slots, and can be provided as an argument to the signal's disconnect() method, allowing you to now disconnect anonymous callables.

This snippet illustrates, how connection objects can be used:

```c++
hydrosig::signal<void()> mySignal;
auto good = mySignal.connect([](){ /* Code that unlimits your credit-card... */ } );
auto bad  = mySignal.connect([](){ /* Code that erases your hard-drive... */ } );

// Blocking the bad one
bad.block()

// Calling the good one, even tho it's anonymous
good();       // good.activate() would also work

// Using the connection object for disconnecting
mySignal.disconnect(bad);

// Have fun! 
mySignal.emit();
```

For further details, see: [Connections](https://github.com/Peterskhan/hydrosig/wiki/Connections).

***

# Emitting signals

Once you have connected some slots to your signals, you can start using the library for your purposes. The 
activation process of the connected slots, is called signal emission. When you emit a signal, it will iterate
trough all of the slots connected to it, and fire the attached callable. There are different ways, how you can
emit your signals. You can either emit your signals normally or in reverse order of connection. You can ignore
the returned value of your slot activations, or you can collect them for further processing. Either way, the 
emission process is performed almost similarly by the signal object.

## Normal emission

To emit your signal you can simply call it's emit() method, with the appropriate number of arguments. The slots
connected to the signal will be fired in the same order you have connected them, and will receive the exact same
arguments, you have provided to the emit() method. If you emit this way, the returned values are swallowed. In 
case you want to monitor the returned values of the slots, you can use [collected signals](#collected-emission).
When you call emit(), the signal will forward iterate trough it's internal slot-list, and activate the slots with
the provided set of arguments. If at any point a slot throws an exception, it is caught and rethrown by the signal,
so you can handle it yourself. Because of this behaviour, it is recommended not to connect slots, that could throw
exceptions, but if you really need to do so, you should place the call to emit() into a try-catch block. 

Some test functions:

```c++
void first(int number) {
    std::cout << "First: " << number << std:: endl;
}

void second(int number) {
    std::cout << "Second: " << number << std:: endl;
}

void flameThrower(int number) {
    if(number != 42) {
        throw "FLAME!!!";
    }
}
```

Connect and the first two functions, and call emit() so you can see the order of emission:

```c++
hydrosig::signal<void(int)> mySignal;

mySignal.connect(first);
mySignal.connect(second);

mySignal.emit(11);            // Output will be: First: 11, Second: 11
mySignal.emit_reverse(11);    // Output will be: Second: 11, First: 11
```

Potentially throwing functions should be treated carefully:

```c++
// Connecting to function that may throw
mySignal.connect(flameThrower);

// Now emit() must be put in a try-catch block
try {
    mySignal.emit(11);
}
catch(const char* exc)
{
    std::cout << "The house is on fire!" << std::endl;
}
```

The emission process takes the blocking mechanism into consideration. If a signal is blocked, and you call emit(), the function will return immediately without performing any other operations. It is the signal's responsibility to take the blocking state of individual slots into account. If while iterating, a signal encounters a blocked (or empty, thus invalid) slot, it will simply ignore it, and move to the next one. 

If for some reason, you need to activate slots in the reverse order you have connected them, you can call the signal's
emit_reverse() method. Same rules apply as for emit(), only the order of slot activation is reversed. Note, that reverse
emission might be a tiny bit slower, but on modern hardware, the overhead becomes ignorable compared to the slot's execution itself.

## Collected emission

Sometimes you may need to monitor each slot upon emitting a signal, by processing the returned values. If you emit your
signals normally, these values are swallowed by the call to emit(). However, in Hydrosig, you can still get this data if 
you need to, by using special types of signals. Each signal type has a nested class inside, called _collected_. You can
declare the collected signal by using the class name _collected_ scoped with the normal signal type. Collected signals
are similar to normal signals, but have an extended interface for collected emission. To emit them using collected mode,
you can call emit_collected() and emit_reverse_collected(). Calling emit() and emit_reverse() work similarly to normal 
signals. It is important, that calling the signal's function call operator (just like in normal signals) refers to emit(),
for collected emission you **must** use the prefixed method names. 

The test function for now:

```c++
int dirtyGlobalNumber = 0;

int increaseDirtyGlobal() {
    dirtyGlobalNumber++;
    return dirtyGlobalNumber;
}
```

You can create and use _collected signals_ as follows:

```c++
// Declare the collected signal type
hydrosig::signal<int()>::collected myCollectedSignal;

// Connect the function multiple times...
// Connecting other functions would also work as expected
myCollectedSignal.connect(increaseDirtyGlobal);
myCollectedSignal.connect(increaseDirtyGlobal);
myCollectedSignal.connect(increaseDirtyGlobal);
myCollectedSignal.connect(increaseDirtyGlobal);
myCollectedSignal.connect(increaseDirtyGlobal);
```

Now you can emit `myCollectedSignal` in collected mode:

```c++
// Emitting the signal in collected mode
std::list<int> results = myCollectedSignal.emit_collected();

// Iterating trough the result-list
for(auto it = results.begin(); it != results.end(); i++) {
    std::cout << *it << " ";
}

// The output would be:
// 1 2 3 4 5
```

The returned values of slot activations are collected by storing them in a list. Depending on your build 
[configuration](https://github.com/Peterskhan/hydrosig/wiki/Configuration), either an std::list or a HList is returned,
containing the collected values. Because of this type of collection, there are some limitations and prerequisites on the
types that can be collected. The type of the collected values must be either Copy-constructible or Move-constructible.
Sometimes you can work around this limitation by not using the values themselves but pointers to them (which are allways
copy- and move-constructible as primitive data-types), but you may need to modify your functions or use custom wrappers.
Most importantly, the return type of the slots must not be void, as in this case there would be no sense of collecting. If either of this two conditions are not met, it will cause a compile-time error. 

For further details, see: [Signals](https://github.com/Peterskhan/hydrosig/wiki/Signals).

***

# Blocking mechanims

Sometimes you need to disable established signal-slot connections only temporarily. It may be necessary for various
reasons, like when you have to issue a time consuming modification on an object, and getting interrupted by an
unexpected signal emission would find your object in an unconsistent state. You may also need to make sure that your
objects ignore signal emissions for other reasons, but you dont want to terminate the connection totally. Hydrosig
provides a blocking mechanism, which allows you to cut off connected slots from signals, or turn off signals completely,
for some time. You can either block a signal totally, or just some of the slots connected to it.

## Blocking signals

Signals have two methods inherited from _signal_base_ which control the blocking state. To block a signal, you can call
block(), to unblock it you can call unblock() respectively. By the way block() expects a boolean argument which is 
defaulted to true, and set this value as the blocking state of the signal. The unblock() method will simply set the
blocking state to false. If you block a signal, any subsequent calls to emit(), emit_reverse() or the function call
operator (for collected signals, collected emissions too) will be ignored. The emission functions check the blocking
state before performing any other operations, and return immediately if the signal object is blocked. As collected
signals (due to the emission method's signature) must return the list of the results from slot activations, they 
logically ignore the calls by returning an empty list.

Our test function:

```c++
bool pleaseDontBlockMySignals() {
    std::cout << "Yeah, I'm free!" << std::endl;
    return true;
}
```

A simple example will do the trick:

```c++
// Creating our signals
hydrosig::signal<bool()> mySignal;

// Connecting the test function some times
mySignal.connect(pleaseDontBlockMySignals);
mySignal.connect(pleaseDontBlockMySignals);
mySignal.connect(pleaseDontBlockMySignals);

// Emitting the signal without blocking
mySignal.emit();

// Output should be: Yeah, I'm free!
//                   Yeah, I'm free!
//                   Yeah, I'm free!
```

Now block the signal completely:

```c++
// Blocking the signal
mySignal.block();

// Trying to emit the blocked signal
mySignal.emit()

// There should be no outputs this time
```

Collected signals are also logically blocked:

```c++
hydrosig::signal<bool()>::collected mySignal;

mySignal.connect(pleaseDontBlockMySignals);
mySignal.connect(pleaseDontBlockMySignals);
mySignal.connect(pleaseDontBlockMySignals);

auto results = mySignal.emit_collected();

for(auto it = results.begin(); it != results.end(); it++) {
    std::cout << *it << std::endl;
}

// There should be no output, as the list is empty
```

For further details, see [Signals](https://github.com/Peterskhan/hydrosig/wiki/Signals).

## Blocking slots

You may not want to block the whole signal, just some specific slots. As slots are normally unreachable for application
code, you can not call block() on them directly. Blocking specific slots is accomplished by using the connection objects, which represent them. If you want to block a slot, just simply call block() on the connection object that was returned when connecting to the signal. Upon emission, signals will check if the slots are blocked when they iterate over them,
and in this case, will skip over them. Slots can be unblocked by calling unblock() on their connection object. It is important to note, that the blocked state of slots are separated from the state of their holding signal, this is why 
it's possible to block individual slots separately. The blocking interface for slots is similar to signal's interface.

Let's look at some demonstration. Test functions are:

```c++
void first() {
    std::cout << "The first one" << std::endl;
}

void second() {
    std::cout << "The second one" << std::endl;
}
```

Now make some connections:

```c++
hydrosig::signal<void()> mySignal;
auto firstConnection = mySignal.connect(first);
auto secondConnection = mySignal.connect(second);
```

And see the blocking in action:

```c++
// Both functions are unblocked
mySignal.emit();  // Output: The first one
                  //         The second one

// Blocking the first() function
firstConnection.block();
mySignal.emit();  // Output: The second one

firstConnection.unblock();

// Blocking the second() function
secondConnection.block();
mySignal.emit()   // Output: The first one
```

For further details, see [Slots](https://github.com/Peterskhan/hydrosig/wiki/Slots).

***

# Terminating connections

As signal-slot connections can be established, they can also be terminated. Terminating a connection between a signal
and a slot is called _disconnection_. Connections may be necessary to terminate for various reasons, for example when
either the signal or the connected object gets destroyed. If that happens, the connection must be terminated to avoid
application crash on the next signal emission. Deriving your objects from [trackable](https://github.com/Peterskhan/hydrosig/wiki/Trackable) can solve this problem, but you may still want to disconnect
objects before their own destruction. Disconnecting is performed by using the signal's interface, which is implemented
as numerous templated overloads for the `disconnect()` method. There are two ways you can choose for disconnection, 
they are both discussed below.

## Using connecting signature

It feels natural to use similar syntax for disconnecting as you do for connecting. For normal functions and member methods, you can get along using this way. In Hydrosig, connections are maintained by using callbacks. For the
two types of callables mentioned, ordinary function pointers are being used. When you call `disconnect()`, the signal iterates trough it's internal slot-list, and checks whether the current slot refers to the function you want to disconnect, by comparing functors to it, trough the provided interface. Comparing the same kind of functors is trivial, but the langauge does not allow programmers to compare pointers to **regular** functions, with pointers to **member** methods. Similar problem arises when the signal needs to compare with a slot, containing a functor for an object-type callable (like a lambda-expression or an std::function). Functor types are implemented in a way, that they can be compared with functors referring to the same type of callables. The limitations are bypassed, by creating a temporary functor from the callable signature you provide to `disconnect()`, and trying to cast it to the type of the currently examined slot's functor. If the conversion succeeds, the functors can be compared normally. If it fails, the functors can not refer to the same callable, and the iteration continues. Upon the first match, callbacks to the signal are removed from the slot to avoid circular calls (see [Slots](https://github.com/Peterskhan/hydrosig/wiki/Slots)), it is deleted by the signal and removed from the internal slot-list. It is important to note, that upon calling `disconnect()`, only one of the established connections for the same callable is removed, if you have multiple slots referencing it, you must disconnect multiple times.

This example shows, how easily you can disconnect a slot using the same syntax you used for connecting.
Our test function is as complex as usual:

```c++
int veryHardMath(int a, int b) {
    std::cout << "Easy stuff..." << std::endl;
    return a + b;
}
```

Now see the how to use `disconnect()`:

```c++
hydrosig::signal<int(int,int)> mySignal;

// Note, that the connecting syntax...
mySignal.connect(veryHardMath);
mySignal.connect(veryHardMath);

// is similar to the disconnecting syntax
mySignal.disconnect(veryHardMath);

// There is still an output, as we only
// disconnected the first slot we have
// created from veryHardMath();
mySignal.emit(1,1);

// Easy stuff...
```
Same rules apply for disconnecting member methods, just call `disconnect()` with a pointer to the object, and the
method name, scoped with the name of the class, like:

```c++
mySignal.disconnect(&object, MyClass::fancyFunction);
```

For further details, see [Signals](https://github.com/Peterskhan/hydrosig/wiki/Signals).

## Using connection objects

In the previous topic, you have seen how to disconnect slots, using the same syntax as for connecting them. What did
we do exactly? Indeed, we have uniquely identified the callable by naming it. For normal functions, naming stands
for just using the function name, for member methods it is supplemented with a pointer to the object instance. But there are some situations, when you can not name the callable you have once connected. Just try to name a lambda-expression.
Do you see the difference? The problem is similar with other object-type callables, like std::functions or custom functors (even that they have names, the language permits you to compare them in most situations). As you can not use the connecting syntax, you must use another way to identify your connections. As you may have noticed, connection objects do
the exact same thing. Hydrosig signals accept connection objects as an argument to their `disconnect()` method. Using
them is just as easy as using the connecting syntax, but may be a little bit unfamiliar for the first time. It's worth
mentioning, that using connection objects for disconnecting is always faster than using the connecting syntax, as no
complex comparisons and type-casts are necessary, the signal only compares it's slot pointer with the slot pointer used
by the connection object.

An example will help you to understand:

```c++
hydrosig::signal<void()> mySignal;

// Connecting anonymous functions
auto hello = mySignal.connect([](){ std::cout << "Hello "; } );
auto bello = mySignal.connect([](){ std::cout << "Bello "; } );

mySignal.emit();    // Hello Bello

mySignal.disconnect(hello);
mySignal.emit();    // Bello   

mySignal.disconnect(bello);
mySignal.emit();    // *** No output ***
```

For further details, see [Signals](https://github.com/Peterskhan/hydrosig/wiki/Signals).