# Kangaru
Kangaru is a simple inversion of control container for C++11. Our goal is to create a container capable of automatic dependency injection that validates itself at compile-time while keeping the simplest interface possible without modifying existing classes. Kangaru is a header only library and can manage multiple level of dependencies, provided instance for single class, service construction with callback and can even inject itself into a service as a dependency!

## Getting Started
Getting started with Kangaru is easy. First of all, you need to include the library:
    
    #include <kangaru.hpp>

Take note that you will need either to add the header to your include paths or to add it to your project.

To reduce possible name conflicts, every declarations are made in the namespace `kgr`. Additionnaly, the namespace kgr is containing the namespace detail which contains implementation detail.

Please feel comfortable and take a look around: [The Container](https://github.com/gracicot/kangaru/wiki/The-Container), [Services](https://github.com/gracicot/kangaru/wiki/Services), 