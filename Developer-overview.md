# Developer overview

## Table of content
- What is this wiki?
- Establishing connections
- asdf
- ...

## What is this wiki?
This overview is intended to describe how the Hydrosig library works behind the scenes.
Each module of the library has a dedicated wiki-page, which explains how these individual
parts are implemented. This page summarizes how these components work together, forming a 
whole.

For further details, see each component's wiki page:
- adsf
- asdf
- asdf

## Establishing connections
The main purpose of the Hydrosig library, is to provide a signal-slot mechanism to the user.
In Hydrosig, signals are objects (unlike for example in Qt, which uses functions as signals).
These signal objects maintain established connections between different objects in your code.
Let's break down the whole connection procedure.

1. The signal's **connect()** method is called
2. A **functor** is created to encapsulate the callable
3. A **slot** is created to form a logical layer over the functor
4. **Internal callbacks** are installed (optional)
5. A **connection object** is returned, forming a handle to the slot 

Now let's discuss each of these five steps one-by-one.
### Calling connect()
When you call a signal's connect() method, you most provide the callable
you wish to connect to the signal. It can be a normal function, a class 
member function, a lambda expression, an std::function or any functor-like
object. If you connect to a class member function, you also have to provide
an object that will execute it.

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
slot-list, or if at connecting to trackable objects, the installation of [callbacks]() for automatic
disconnection fails.

Calling connect() is exception safe, if at any point an exception is thrown, the
signal will be in the state it was before the call (strong guarantee).

### Creating functors
Functors are created by calling the appropriate make_fun() function. This function has several
templated overloads, the implementation allways will choose the appropriate version, depending
on the provided arguments. Functors for callables of each different argument counts have abstract
base classes defining the function call operator as pure virtual. It is then implemented in each
of the derived classes for different types of callables of the same argument count. The created
functors (due to the polymorphic behaviour) are allocated on the heap. If the allocation process
fails, the called make_fun() returns a nullptr. Functors are activated via the function call
operator, declared in the appropriate _functor_base_ class. Created functors must be manually
deleted, but deletion is automatically handled in the slots encapsulating them.

For further details, see [Functors](https://github.com/Peterskhan/hydrosig/wiki/Functors).

### Creating slots
Slots are internal types used in Hydrosig, and are meant to provide a logical layer over the
functors they encapsulate, and represent an established signal-slot connection. They internally
store a functor object (trough a pointer to a polymorphic base class). Slots are responsible for
the lifetime of the encapsulated functor, optionally handling automatic disconnection if necessary,
and the [blocking]() mechanism. Slots are also allocated on the heap,
their lifetime managed by the signal which creates them. Normally slots are unaccessible for user
code, due to their sensitive nature within the library (object lifetime management, installed callbacks,
etc.), altough in certain situations you have to manipulate them individually. For this purpose, you can
use [connection objects]() returned from the signal's connect() method.

For further details, see: [Slots](https://github.com/Peterskhan/hydrosig/wiki/Slots)
 






