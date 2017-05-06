Hydrosig comes as a fully functional library, which is suitable for general needs, but you can configure some of it's behaviour if you want to. Configuration is done by manually modifying some of the header files used by the library. Mostly, these modifications are just commenting out a macro, but there are more complicated parts too.

## Toggle library namespace
In Hydrosig, all library component sources are enclosed within the _hydrosig_ namespace. For better readability, and compatibility, the namespace is surrounded by the macros HYDROSIG_NAMESPACE_BEGIN and HYDROSIG_NAMESPACE_END. By default, if you want to use any component of the library, you have to use the proper scoping, like:
```c++
hydrosig::signal<void()> onButtonClicked;
```
The scoping can be omitted by using _typedefs_ or _using_ statements, but this is not flexible, as you have to specify it for every particular component type or same type with different arguments. The usage of the namespace can be turned off, using the following steps:
- Navigate to the _"src"_ folder
- Open the file: _config.h_
- Comment out the macro: HYDROSIG_ENABLE_NAMESPACE 

Altough, be careful when turning off the default namespace, as the library uses common names for it's internals, and that can lead to compatibility issues with other libraries: for example Qt uses "signal" and "emit" as keywords (see [Qt](Qt) comparison page).

## Toggle thread synchronisation
The Hydrosig library can be used in multithreaded environments, as the library synchronises itself when used across multiple threads. Altough, if you want to use it in single threaded applications, you may be better disabling the unnecessary synchronisation for performance considerations. Synchronised classes of the library will contain their synchronisation primitives regardless of this configuration to keep binary compatibility, but you can turn off their runtime usage. To disable thread synchronisation:
- Navigate to the _"src"_ folder
- Open the file: _config.h_
- Comment out the macro: HYDROSIG_SYNCHRONISE_THREADS

Disabling thread synchronisation in single threaded environments does not harm anything, but make sure to use the syncrhonisation option if you are planning to support multiple threads.

## Toggle Hydrogen data-types
As a standalone library, Hydrosig does not depend on any third party libraries, so you can use it without having any dependencies. In this case, the library will internally use data-types provided by the C++11 standard. Otherwise, you can use Hydrosig with data-types provided by the Hydrogen framework, of which Hydrosig is a submodule. The affected data-types are container types, thread synchronisation classes, and smart memory managing pointers. Hydrogen data-types are disabled by default, if you have the sources of Hydrogen, you can turn on their usage by:
- Navigating to the _"src"_ folder
- Opening the file: _config.h_
- Uncommenting the macro: HYDROSIG_HYDROGEN_AVAILABLE

Make sure to have all the affected component's Hydrogen sources are available for your compiler, otherwise you will get compile errors. 

_Note: Hydrogen is currently in very early development, this option is present for forward compatibility._

## Using custom data-types
Aside from the default and the Hydrogen data types, you can use your custom classes in Hydrosig. The following list shows what data-types you can customize individually: 
- Lists
- Shared, Unique and Weak smart pointers
- Mutexes
- Lock-guards

To modify these components for using your custom types, change the proper entry at the top of _macros.h_ in the _"src"_ folder. Be aware that your data-types should at least minimally be compliant to the standard, as such behaviour is expected and built upon in the library. 

As for lock-guards, you have to modify the thread synchronisation macros mentioned above. 
**Warning:** make sure to keep the _"this->m_mutex"_ syntax, or you will get compilation errors caused by internal template inheritance.
