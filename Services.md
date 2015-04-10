Every class managed by the container is considered a service, whether it's a "single" class or not, abstract or concrete. We suggest you have read the `The Container` page before engaging reading this page.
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

    namespace kgr {
        template<> struct Service<A> : NoDependencies {};
    }

You just made it! Now the container knows that struct A is a service, and knows it has no dependency!
### Dependencies
In order to make a service dependent of another service, you have to make your service struct extends from Dependency. Dependency is a variadic template struct that has every dependency as a template argument. You can use it this way:

    namespace kgr {
        template<> struct Service<A> : Dependency<B> {};
    }

Or this way:

    namespace kgr {
        template<> struct Service<A> : Dependency<B, C, D> {};
    }

Now that you service A is dependent of let's say the serivce B and C, then you must receive them in your class constructor. The struct A now should look like this:
    
    struct A {
        // A needs B and C
        A(shared_ptr<B> b, shared_ptr<C> c) : b{b}, c{c} {}
        
        shared_ptr<B> b;
        shared_ptr<C> c;
    };

Please note that every service are sent as a shared_ptr. If you don't want your class to be the owner of it's resources, you can take a weak_ptr as it's constructor argument.
### Single Services
Single services are really useful and it's the container's main purpose. You can make a single service simply be making your service struct extends from Single. Here's an example:

    namespace kgr {
        template<> struct Service<A> : NoDependencies, Single {};
    }

Now every instances returned by the container is the same. You can test it like that:

    auto a1 = container->service<A>();
    auto a2 = container->service<A>();
    
    cout << (a1 == a2 ? "true":"false") << endl; // the output will be "true"

For more advanced method to manage services, please read the page "Advanced Service Management"