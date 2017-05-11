## Motivation
In object-oriented programming, as the name implies, the logic of an application is implemented by object instances and their relations. There are a lot of different [programming paradigms](https://en.wikipedia.org/wiki/Programming_paradigm) used in software development, you should be aware of. In object-oriented design, objects need to interact with each other, this is called inter-object communication. 

The signal-slot mechanism is one form of implementing these object-relations. It is most widely used in GUI (Graphical User Interface) development, where the application needs to respond to generic user interaction, like clicking a button. Altough, the user input itself is generic, the code that handles the application's response is software specific. It would be a great practice to somehow decouple the code that detects such events like user interaction from the code that handles it.

## Signals and slots
In signal-slot systems the objects are communicating by using signals. If the occurance of an event is detected by an object, it emits a signal which in turn notifies all connected objects - called slots. A slot is another object within the signal, which holds some kind of reference to the code that is executed when the signal is emitted. 

> Note: 
> The term event is used in the common meaning, a specific action, representing that something notable happened - 
> like an object's internal state changed, a button has been clicked, or a data-packet has arrived trough the network.
> The technical representation of an event - used in systems containing event processing loops - is irrelevant in 
> Hydrosig's context, and is a subject of another library.

A connection between a signal and it's slots is a one-to-many relationship. Note, that a callable entity (function or invokable object) can be used with as many signals as you wish. Activation of a signal is called _emission_. When you emit a signal, all of the connected slots are invoked in the sequential order of connection. Signals can invoke slots which are expecting parameters, you can supply the signal with the required arguments, and it will forward it to all of the slots when it invokes them.

> Note:
> The exact definition of signals and slots differ from one implementation to another. In the context of the Hydrosig 
> library, a signal is an object, which manages it's slots; while a slot is another object, which holds some kind of 
> reference to the invokable entity it represents.

## Connections
Connections between signals and callable entities can be established _(connecting)_, terminated _(disconnecting)_, temporarily suspended _(blocking)_. The signal can be activated _(emission)_, which will activate all of the connected slots, which are not otherwise blocked. In the emission process, the signal supplies the necessary arguments to the slots by forwarding them what the caller provides to it. Notably, the type of the provided arguments can be checked at compile-time, so the compiler can help detecting type mismatches, which means that the implementation is type-safe. Type-safety does not mean, that the argument types must exactly match, it means that the types must be compatible. This nature provides extreme flexibility, while preserving safety.

In Hydrosig, signal-slot connections are automatically managed in terms of object lifetime - connections are terminated automatically when one of it's participants are destroyed. The library provides classes for manual connection management, in case the programmer want to manage individual connections. These management operations, thus can be applied globally at the signal-level (all slots are affected) or at the slot-level.

Note, that establishing signal-slot connections between objects do not hardly affect the object itself. This means, that these connections are independent from each other. You can connect as many callables to the same signal, and you can connect as many signals to the same callable as you want. You can even chain signal emissions together, by connecting a signal to another signal, creating a hierarchical order of slot invocations. Signals can either be standalone objects, or (more commonly) be a member of an object. Callable entities are also not necessary to be objects, they can be regular functions too.

## Read more
This covers the conceptual background of what the Hydrosig library implements. To apply this knowledge in practice, and get started using the Hydrosig, check out the following pages:
- [Hello World](Hello-world)
- [Tutorials](Tutorials)
- [Examples](Examples)

As these concepts are not written in stone, and the actual implementation differs from library to library, it is hard to talk about it in much more detail. If you want to read more about signals and slots, and other similar programming patterns check out these articles:
- [Signals and slots](https://en.wikipedia.org/wiki/Signals_and_slots)
- [Observer pattern](https://en.wikipedia.org/wiki/Observer_pattern)
- [Signal programming](https://en.wikipedia.org/wiki/Signal_programming)
- [Event-driven programming](https://en.wikipedia.org/wiki/Event-driven_programming)
