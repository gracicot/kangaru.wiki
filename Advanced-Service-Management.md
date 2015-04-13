We are assuming here that you have read the other pages. In this page we are talking about advanced method to use Kangaru to manage services

### Overriding services
Sometime you will want to override services to change the child class of a service used by your application or change the behaviour of an existing code. The container allow polymorphic resolution of a service instance. Note that this feature is exclusive to Single services, as it deals with instances. You can make a service overriding another by making your service struct extending Overrides:

    namespace kgr {
        template<> struct Service<A> : NoDependencies, Single {};
        template<> struct Service<B> : NoDependencies, Overrides<A> {};
    }

You can override any number of service:

    namespace kgr {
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

    namespace kgr {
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

However, if your service is not single, you can keep an instance of the service as a shared_ptr safely, as the container do not need to keep track of it's instances.

### Polymorphic Resolution of the container
The container can resolve itself in a polymorphic manner. In english, this means that if your container instance is of the type `MyContainer`, it can know this fact and then inject itself as a `MyContainer`. How do you achieve this magic trick? It's as simple as that:

    namespace kgr {
        template<> struct Service<A> : Dependency<MyContainer> {};
    }

The dependency is `MyContainer`, so the Container will try to convert itself into a `MyContainer` and then inject its instance into the service. Please note that if the conversion fail, it will inject a nullptr. Your service will now look like this
    
    struct A {
        // A needs MyContainer
        A(shared_ptr<MyContainer> c) : c{c} {
            c->make_potato(); // You can call methods of the MyContainer.
        }
        
        // Our service is not Single, it's okay to keep the container as a shared_ptr
        shared_ptr<MyContainer> c;
    };

If you survived this tutorial/documentation, then you are good! You can use Kangaru with all of it's potential!