## Motivation
In object-oriented programming, as the name implies, the logic of an application is implemented by object instances and their relations. There are a lot of different [programming paradigms](https://en.wikipedia.org/wiki/Programming_paradigm) used in software development, you should be aware of. In object-oriented design, objects need to interact with each other, this is called inter-object communication. 

The signal-slot mechanism is one form of implementing these object-relations. It is most widely used in GUI (Graphical User Interface) development, where the application needs to respond to generic user interaction, like clicking a button. Altough, the user input itself is generic, the code that handles the application's response is software specific. It would be a great practice to somehow decouple the code that detects such events like user interaction from the code that handles it.

## Signals and slots
In signal-slot systems the objects are communicating by using signals. If the occurance of an event is detected by an object, it emits a signal which in turn notifies all connected objects - called slots. A slot is another object within the signal, which holds some kind of reference to the code that is executed when the signal is emitted. 

A connection between a signal and it's slots is a one-to-many relationship. Note, that a callable entity (function or invokable object) can be used with as many signals as you wish. Activation of a signal is called _emission_. When you emit a signal, all of the connected slots are invoked in the sequential order of connection. Signals can invoke slots which are expecting parameters, you can supply the signal with the required arguments, and it will forward it to all of the slots when it invokes them.



