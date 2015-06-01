The container is the central piece of the library, it's where the magic is done. It does not rely on any reflection mechanism of any sort, it's just some template tricks!

You could see a simplified header as this:

    struct Container {
        template<typename T>
        void instance(std::shared_ptr<T> service = nullptr);

        template<typename T>
        std::shared_ptr<T> service();

        template<typpename T>
        auto invoke(T function);

        template<typename T>
        void callback(T callback);

        virtual void init();
    }

You have five methods at your disposition
* instance
* service
* callback
* init
* invoke

## instance
Instance basically register an instance of a class configured as "Single". As you can see from the header, you can optionally send it your own instance of the service or, when no instance is sent, the container will instantiate the instance itself. The template parameter is simply the type of your service.
You can use it this way :

    container->instance<A>();
    container->instance(make_shared<B>(42));

Here we ask the container to construct and register the service A. Then, we provide the container an instance of B as the instance of B the container should use.

## service
Service is the most crucial function of the container. It returns a service and construct it if needed. The service is in form of a shared_ptr. the template parameter is simply the type of the service you ask for.
You can use it this way :

        auto myA = container->service<A>(); // I just got a fully constructed A!

## callback
Callback is used to provide the container a callback needed to construct a specific service. Callback can only be used for a service not considered as "Single". Providing a callback for a service that only have one instance within the container does not make sense. The callback must receive the dependency the service need and must return a shared_ptr of your service. 
You can use it this way : 

    // E  will now be constructed using this callback.
    container->callback<E>([](shared_ptr<B> b, shared_ptr<A> a) {
        cout << "a E is built" << endl;
        return make_shared<E>(b, a);
    });

    // This will produce "a E is built" in the console
    auto theE = container->service<E>();

## init
Init is there only to setup the container. It usually serves to call `instance` in the right order for each single service. It does nothing by default.
You can use it this way : 
    
    // MyContainer is simply a class extending Container
    void MyContainer::init()
    {
        instance(make_shared<A>(8));
        instance<B>();
    }

## invoke
The `invoke` method is here to help you call functions that need services as parameter. Let's say we have the service A, B and C and this function:

    int someOperation(shared_ptr<A> a, shared_ptr<B> b, shared_ptr<C> c);

You can make the call to this function easier with the invoke function:

    int result = container->invoke(someOperation);

## make_container
Make container is not a member method of the container. It just serves as a factory function to build and call init properly. 
You can use it this way : 

    auto container = make_container();

You can also use it to get the container of your type :

    // MyContainer is a class extending Container, calling it's contructor with a int
    auto container = make_container<MyContainer>(12);


And... that's all folks! If you survived this tutorial, you earned my gratitude! As you could see, using the container is easy and can save you a lot of trouble.