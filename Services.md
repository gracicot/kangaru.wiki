_This page assumes that you read the `Container` page_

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
### Dependencies
In order to make a service dependent of another service, you have to make your service struct extends from Dependency. Dependency is a variadic template struct that has every dependency as a template argument. You can use it this way:

    namespace sioc {
        template<> struct Service<A> : Dependency<B> {};
    }

Or this way:

    namespace sioc {
        template<> struct Service<A> : Dependency<B, C, D> {};
    }

Now that you service A is dependent of let's say the serivce B, you must receive it in your class constructor. The struct A now should look like this:
    
    struct A {
        // A needs B
        A(shared_ptr<B> b) : b{b} {}
        
        shared_ptr<B> b;
    };

Please note that every service are sent as a shared_ptr. If you don't want your class to be the owner of it's resources, you can take a weak_ptr as it's constructor argument.
### Single Services
Single services are really useful and it's the container's main purpose. You can make a single service simply be making your service struct extends from Single. Here's an example:

    namespace sioc {
        template<> struct Service<A> : NoDependencies, Single {};
    }

Now every instances returned by the container is the same. You can test it like that:

    auto a1 = container->service<A>();
    auto a2 = container->service<A>();
    
    cout << (a1 == a2 ? "true":"false") << endl; // the output will be "true"

### Overriding services
Sometime you will want to override services to change the child class of a service used by your application or change the behaviour of an existing code. The container allow polymorphic resultion of a service instance. Note that this feature is exclusive to Single services, as it deals with instances. You can make a service overriding another by making your service struct extending Overrides:

    namespace sioc {
        template<> struct Service<A> : NoDependencies, Single {};
        template<> struct Service<B> : NoDependencies, Overrides<A> {};
    }

You can override any number of service:

    namespace sioc {
        template<> struct Service<A> : NoDependencies, Single {};
        template<> struct Service<B> : NoDependencies, Overrides<A, C, Y> {};
    }

This example will work only if the struct B is extending A, C and Y.
Please note that in order to the container to know that your service overrides these, it must be instanced using the `instance` method of the container in the right order:

    void MyContainer::init()
    {
        // Now that our container knows B, every request of an A, C and Y will be the instance of B
        instance<B>();
    }

Be careful if you have multiple services overriding each other, as you can cancel the overriding process. Let's say that you have a `Service<P>` and a `Service<S> : Overrides<P>`, you must NOT make this error:

    void MyContainer::init()
    {
        // The instance of S is known as a S and P, because S overrides P.
        instance<S>();

        // With the explicit declaration of a new P, we are cancelling the overriding process as
        // we asking the container to register this new P as the instance of P, thus cancelling 
        // the previous override
        instance<P>();
    }

### Container Aware services
Sometimes, there's services that must manage other services. That's why the container can inject itself as a dependency. You can make a container aware service like this:

    namespace sioc {
        template<> struct Service<A> : Dependency<Container> {};
    }

For that to work properly, you must receive the container in your constructor:
    
    struct A {
        // A needs Container
        A(weak_ptr<Container> c) : c{c} {}
    };

Please note that if your service is a `Single`, we **highly** suggest to use the container as a weak_ptr if you intend to keep the container as a member of your service. A keeping the container as a shared_ptr will instantly cause a memory leak.

Remember that it's **only** the case of your service is `Single`
The ideal way of doing so would be like this:
    
    struct A {
        // A needs Container
        A(shared_ptr<Container> c) : c{c} {
            // I can use it safely there, as the instance of the shared_ptr will be
            // out of scope after the constructor
        }

        // In order to keed the instance for later, you must use a weak_ptr or you will end up 
        weak_ptr<Container> c;
    };

However, if your service is not single, you can keep an instance of the service as a shared_ptr safely, as the container do not need to keep track of the instances.

### Polymorphic Resolution of the container
The container can resolve itself in a polymorphic manner. In english, this means that if your container instance is of the type `MyContainer`, it can know this fact and then inject itself as a `MyContainer`. How do you achieve this magic trick? It's as simple as that:

    namespace sioc {
        template<> struct Service<A> : Dependency<MyContainer> {};
    }

The dependency is `MyContainer`, so the Container will try to convert itself into a `MyContainer` and then inject it's instance into the service. Please note that if the conversion fail, it will inject a nullptr. Your service will now look like this
    
    struct A {
        // A needs MyContainer
        A(weak_ptr<MyContainer> c) : c{c} {
            c->make_potato(); // You can call methods of the MyContainer.
        }
    };

If you survived this tutorial/documentation, then you are good! You can use SIOC with all of it's potential!