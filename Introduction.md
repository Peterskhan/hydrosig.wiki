## Motivation
In object-oriented programming, as the name implies, the logic of an application is implemented by object instances and their relations. There are a lot of different [programming paradigms](https://en.wikipedia.org/wiki/Programming_paradigm) used in software development, you should be aware of. In object-oriented design, objects need to interact with each other, this is called inter-object communication. 

The signal-slot mechanism is one form of implementing these object-relations. It is most widely used in GUI (Graphical User Interface) development, where the application needs to respond to generic user interaction, like clicking a button. Altough, the user input itself is generic, the code that handles the application's response is software specific. It would be a great practice to somehow decouple the code that detects such events like user interaction from the code that handles it.



