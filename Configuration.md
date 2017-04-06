_*** This page will be extended later. ***_

To modify the build configuration of Hydrosig, address these
macros in the [macros.h](https://github.com/Peterskhan/hydrosig/src/macros.h) header.

/*****************************************************
 * Enables the usage of containers provided by the
 * Hydrogen framework. Define this macro if the
 * sources of Hydrogen are available. If the sources
 * are not available and this macro is left undefined,
 * the STL containers will be used across the library.
 ****************************************************/
/// #define HYDROSIG_USE_HYDROGEN_CONTAINERS

/*****************************************************
 * Enables the usage of thread synchronisation
 * primitives. Define this macro if multithreading
 * support is needed. In single threaded applications
 * it is better not to define this macro, to avoid
 * the overhead of unnecessary synchronisation.
 ****************************************************/
 /// #define HYDROSIG_USE_THREAD_SYNCHRONISATION

/*****************************************************
 * Enables the usage of thread synchronisation
 * primitives provided by the Hydrogen framework.
 * Define this macro if the sources of Hydrogen are
 * available. If the sources are not available and
 * this macro is left undefined, the standard C++11
 * implementation will be used across the library.
 ****************************************************/
/// #define HYDROSIG_USE_HYDROGEN_SYNCHRONISATION