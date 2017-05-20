## Features

Hydrosig provides most of the features that the Boost::signals2 libary offers. Here are the key feature differencies between the two implementations:

Boost:
- **+** Slot call groups
- **+** Postconstructors / Predestructors
- **+** Shared connection blocks
- **+** Pull combiner model

Hydrosig:
- **+** Customizable internal types
- **+** Customizable thread synchronisation
- **+** Push combiner model
- **+** Collected emission model

## Advantages & Disadvantages

Boost provides slot call groups, that allow the user of the library to manipulate the order of slot activation during emission. This feature is missing from Hydrosig, as it is only needed rarely. If you need your slots to be in a specific order, connect them accordingly, or reconnect them when the given ordering does not fit your needs.

The Boost implementation provides postconstructors and predestructors. Postconstructors can be used to act like a constructor, but they can completely access the object because the real constructor has been already executed. Predestructors are similar in that manner, they can run before the real destructor, dealing with resource deallocation, cleaning up, etc. The Boost libraries use these features for making objects that can track themselves, altough it is stated that the use of them is purely optional and not essential for using the _signals2_ library. In Hydrosig, these features are omitted due to this pure optionality. If you need these functionalities, you can easily implement your own classes with postconstructors and predestructors.

Shared connections are used similarly to shared pointers, that will automatically handle resource cleanup when the last of the tracking pointers is destroyed. Shared connections are used to automatically disconnect signal-slot connections, when the last of these objects is destroyed. Currently Hydrosig does not provide shared connections, but they will be added in the future.

Combined emission is supported by both Boost and Hydrosig. In the Pull model used by the Boost libraries, the combiner class pulls the results of slot activations, through slot call iterators. The Hydrosig implementation is based on the Push model, in which the signal activates a slot, then pushes the returned value to the combiner. The important differencies are well documented by Boost, you can read about it [here](http://www.boost.org/doc/libs/1_63_0/doc/html/signals2/rationale.html#idp612777584).

## Compatibility