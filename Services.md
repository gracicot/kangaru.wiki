# Services
Every class managed by the container is considered a service, whether it's a "single" class or not.
#### Single services
Single service are classes that meant to have only once instance within the container. If you want to share an instance of a services across all you application, you should declare it as a "Single". For a single, it's possible to provide the container your own instance.
#### Non-Single services
Non-Single services are just a service that is constructed every time it is injected or requested. The container will behave as a fancy factory. For a non-Single service, it's possible to provide a callback that will be used every time the container need to make a new instance.
## Declaring a service
In order to make a class to become a service, you wont need to modify your class. All you have to do, it's to declare a service. The service struct will contain the meta information of your service. This is an example of the simplest service. Let's say you have this class that must become a service:

    struct A {
        A(int n = 0) : n{n} {};
        
        int n = 0;
    };

All you have to do is to declare this struct (in this namespace):

    namespace sioc {
        template<> struct Service<A> : NoDependencies {};
    }

You just made it! Now the container knows that struct A is a service, and knows it has no dependency!