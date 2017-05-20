## Features
The differencies between Hydrosig and the libsigc++ library is more conspicuous than in the case of Boost. There are major feature differencies, that are listed below.

libsigc++:
- **+** Signature adaptors
- **+** Bound arguments
- **+** Composed functors
- **+** Direct slot access

Hydrosig:
- **+** Advanced connection management
- **+** Cleaner signal syntax
- **+** Manual connection activation
- **+** Thread safety

## libsigc++ features

The libsigc++ library provides some adaptors that can alter the signature of slots that can be connected to a signal. In Hydrosig, it is necessary that the types in the signature must be compatible, and the number of arguments are matching. Adaptors however can act as a middle layer, and make possible that slots with different number of arguments can be connected to a signal. Altough not provided by Hydrosig, you can write your own adaptor classes/functions easily. Detailed information about adaptors [here](https://developer.gnome.org/libsigc%2B%2B/2.2/group__adaptors.html).

As a subgroup of adaptors, libsigc++ provides support for bound arguments. A bound functor allows you to completely omit an argument from a call, by making it automatically using a bound value. This method also allows you to connect slots to signals with different number of arguments. Hydrosig does not provides this functionality, but allows you to use bound functors from almost any sources, like std::bind, boost::bind or libsigc::bind.

In libsigc++ you can also combine more functors into one. This is called functor composition. When you compose two functors together, you get a functor which expects the arguments of both sub-functor it is composed from. Hydrosig does not provide this functionality, but supports the usage of composed functors as well as it supports any other custom functors.

The libsigc++ library exposes almost all of it's types to the client code. Using libsigc++, you can have direct access to a signal's internal slot list through iterators, to the slots themselves and much more. You can also directly create slots by using _libsigc::make_fun_ and _libsigc::ptr_fun_. Hydrosig is more restrictive about this matter, and only allows you to manipulate it's internals through a well-defined public API, ensuring that client code can not break the library's internals. Such an API is the connection object system, which allows you to have access to the slots within reasonable limits.

## Hydrosig features

Hydrosig provides advanced connection management opposed to the libsigc++ library. The connection object system allows you to manage your connections in an advanced manner, like scoped connections, both signal level and slot level management, and so on. A future release will also provide shared connections, an idea borrowed from the Boost libraries.

Altough not a functional difference, syntactical differencies are present between the two implementations. Hydrosig code does not contain complicated syntax, that is necessary when you use the libsigc++ library. Differencies include signal declaration, signature syntax, connection, disconnection and much more. An easier syntax allows others to concentrate less on what your code is, and more on what it does. 

The connection object system in Hydrosig also allows you to manually activate a connection by triggering the representative connection object. This way you can activate otherwise contextually unavailable callables, such as lambda functions or functors, without the emission of the signal and activating all other slots connected to it. 

The biggest difference between libsigc++ and Hydrosig, is that Hydrosig is designed for multithreaded environments. When working with libsigc++, you have to take care of all synchronisation accross different threads, while in Hydrosig this is the automatic behaviour, and does not need that much effort from the client code.

## Compatibility

Both Hydrosig and libsigc++ use common names for it's types, like signal, slot, emit, etc. Therefore using both libraries within the same project can lead to name conflicts. These errors can be avoided with the proper usage of namespaces. Make sure, that if you use libsigc++ types, you scope them with libsigc::type, and Hydrosig types with hydrosig::type accordingly.