Hydrosig comes as a fully functional library, which is suitable for general needs, but you can configure some of it's behaviour if you want to. Configuration is done by manually modifying some of the header files used by the library. Mostly, these modifications are just commenting out a macro, but there are more complicated parts too.

## Disabling library namespace
In Hydrosig, all library component sources are enclosed within the _hydrosig_ namespace. For better readability, and compatibility, the namespace is surrounded by the macros HYDROSIG_NAMESPACE_BEGIN and HYDROSIG_NAMESPACE_END. By default, if you want to use any component of the library, you have to use the proper scoping, like:
```c++
hydrosig::signal<void()> onButtonClicked;
```
The scoping can be omitted by using _typedefs_ or _using_ statements, but this is not flexible, as you have to specify it for every particular component type or same type with different arguments. The usage of the namespace can be turned off, using the following steps:
- Navigate to the _"src"_ folder
- Open the file: _config.h_
- Comment out the macro: HYDROSIG_ENABLE_NAMESPACE 

Altough be careful when turning off the default namespace, as the library uses common names for it's internals, and that can lead to compatibility issues with other libraries: for example Qt uses "signal" and "emit" as keywords (see [Qt](Qt) comparison page).