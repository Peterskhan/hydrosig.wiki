# Home

**Hydrosig** (**Hydrogen-Signals**) is a type-safe C++ callback library which implements the well-known signal-slot mechanism. Signals are key to event driven (such as GUI) programming, allowing easy to understand inter-object communication across application components, threads, etc. A familiar concept to this are the delegates found in the C# langauge. Hydrosig have been strongly influenced by several other C++ libraries, such as boost::signals2, libsigc++ and the Qt libraries. Hydrosig forms the foundation of the extended signal-slot system in the Hydrogen framework, but released as a standalone, free-to-use and open-source library.

## Compiler support & Dependencies
Hydrosig is written in pure C++, and does not depend on any third-party libraries. All you need to have is a standard compliant C++ compiler, which supports the features provided by C++11 (memory-management, move-semantics, multithreading, etc). For integrability with the Hydrogen framework, the library can be configured to use Hydrogen data-types, but this is optional and not enabled by default. For further details about configuring Hydrosig, see the [Configuration](Configuration) page below. As the library does not depend on any platform specific code, it should be compatible with either Windows, Linux or OSX. The code is tested with the following compilers:
- MinGW 4.8.1 Windows10 (64 bit) - _Memory leakage occurs when multithreading is enabled._
- GCC 5.4.0 Ubuntu 16.04 (64 bit)

## Setting up
To use Hydrosig you first need to get the source code. The library is header only, and does not depend on any runtime DLLs. Once you got the sources, you can start installing and using the library. The installation of Hydrosig is an easy process, in most cases just requires you to include the necessary header files. In other situations, you may need to make some configurations by modifying some of the macros used by the library. See the links for further information.
- [Getting the sources](Getting-the-sources)
- [Configuration](Configuration)

## Getting started
This section helps you to get started with Hydrosig. On the Introduction page, you find detailed description of the signal-slot mechanism, if you are not familiar with the concept. The Hello World page shows you the most basic applications of using signals and slots. On the tutorials page, you get introduced to the more advanced features of the library, including connection management, secure memory management, and copy/move behaviour of signals and other components. The Examples page has several fully worked out examples, that show the proper use of the concepts covered by the library.

- [Introduction](Introduction)
- [Hello World](Hello-World)
- [Tutorials](Tutorials)
- [Examples](Examples)

## Resources
In this section, you can find detailed information about each component of the library, and find answers for questions about contribution and licensing. In the Component overview, you can get familiar with each library element in detail, including their internal working methods. On the API Reference page, you can find the detailed documentation of each library component. On the Contribution page you can get some information if you want to contribute to Hydrosig, while the License page covers questions about the licensing of the library.

- [Component overview](Component-overview)
- [API Reference](API-Reference)
- [Contribution](Contribution)
- [License](License)

## Comparisons
This section contains comparisons between Hydrosig and other popular implementations of the signal-slot mechanism. The comparisons mention feature differences, advantages and disadvantages between the implementations, as well as compatibility considerations.

- [boost::signals2](Boost)
- [libsigc++](libsigc)
- [Qt](Qt)
