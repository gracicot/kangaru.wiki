# SIOC: Simple Inversion Of Control
Sioc is a simple inversion of control container for C++11. Our goal is to create a container capable of automatic dependency injection that validates itself at compile-time while keeping the simplest interface possible without modifying existing classes. SIOC is a one header library and can manage multiple level of dependencies, provided instance for single class, service construction with callback and can even inject itself into a service as a dependency!

## Getting Started
Getting started with sioc is easy. First of all, you need to include the library:
    
    #include <sioc.hpp>

Take note that you will need either to add the header to your include paths or to add it to your project.

To reduce name conflicts, every declarations are made in the namespace sioc. Additionnaly, the namespace sioc is containing the namespace detail which contains implementation detail.