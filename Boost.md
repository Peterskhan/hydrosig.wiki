## Features

Hydrosig provides most of the features that the Boost::signals2 libary offers. Therefore the list of differencies are not too long. Here are the key feature differencies between the two implementations:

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

## Boost features

Boost provides slot call groups, that allow the user of the library to manipulate the order of slot activation during emission. This feature is missing from Hydrosig, as it is only needed rarely. If you need your slots to be in a specific order, connect them accordingly, or reconnect them when the given ordering does not fit your needs.

The Boost implementation provides postconstructors and predestructors. Postconstructors can be used to act like a constructor, but they can completely access the object because the real constructor has been already executed. Predestructors are similar in that manner, they can run before the real destructor, dealing with resource deallocation, cleaning up, etc. The Boost libraries use these features for making objects that can track themselves, altough it is stated that the use of them is purely optional and not essential for using the _signals2_ library. In Hydrosig, these features are omitted due to this pure optionality. If you need these functionalities, you can easily implement your own classes with postconstructors and predestructors.

Shared connections are used similarly to shared pointers, that will automatically handle resource cleanup when the last of the tracking pointers is destroyed. Shared connections are used to automatically disconnect signal-slot connections, when the last of these objects is destroyed. Currently Hydrosig does not provide shared connections, but they will be added in the future.

Combined emission is supported by both Boost and Hydrosig. In the Pull model used by the Boost libraries, the combiner class pulls the results of slot activations, through slot call iterators. The Hydrosig implementation is based on the Push model, in which the signal activates a slot, then pushes the returned value to the combiner. The important differencies are well documented by Boost, you can read about it [here](http://www.boost.org/doc/libs/1_63_0/doc/html/signals2/rationale.html#idp612777584).

## Hydrosig features

Opposed to Boost, the internal types used by Hydrosig are highly customizable. You can configure smart pointer types, list types, thread synchronisation types and much more when using Hydrosig. For details, check out the [Configuration](Configuration) page. 

When working with the combined emission model, Hydrosig uses the Push model for aquireing the results of slot activations. In this model, the signal is responsible for getting the returned value from the slot, then pushing it to the combiner object, instead of the combiner pulling the result from the slot directly. This way you can use combiners that know nothing about the internal representation of the signal they operate on. This model is slightly less reusable, but feels a bit more natural and straightforward to implement. Details can be found in the Boost [documentation](http://www.boost.org/doc/libs/1_63_0/doc/html/signals2/rationale.html#idp612777584).

Collected emission is a feature that is available in Hydrosig, but is not provided by Boost out of the box. When you emit your signals using collected mode, the return value of the emission is a list of all the values that the slots have returned. You can use collected emission with hydrosig::signal::collected objects. In Boost you can only achieve this behaviour through using custom combiners that create the list for you. 

## Compatibility

Both Hydrosig and Boost use common names for it's types, like _signal_, _slot_, _emit_, etc. Therefore using both libraries within the same project can lead to name conflicts. These errors can be avoided with the proper usage of namespaces. Make sure, that if you use Boost types, you scope them with _boost::signals2::type_, and Hydrosig types with _hydrosig::type_ accordingly.