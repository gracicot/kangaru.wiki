Some of the container's function can accept additional parameters. Here's a list of method that accept these parameters and how to use them.
## make_container
make_container, just like std::make_shared, can accept any number of parameters to forward to the constructor. You can use it like this:

    struct MyContainer : Container {
        MyContainer(int);
    };
    
    // ...
    
    auto container = make_container<MyContainer>(4);

## service
The service function can receive parameters to forward to the service's constructor. Let's say we got this service:

    struct A {
        A(service_ptr<B> b, double n = 0);
    };
    
    // ...
    
    auto myA = container->service<A>(6.8);

Please note that if you want to have a service with dependency to a service that receive additional parameters, they must be contructible without these parameter (they must be optionnal). The container call `service()` for each dependencies without parameters.

Single services must be constructible without additional parameters. Otherwise, the container will fail to compile.

## Callbacks
Callbacks for non-single service can receive any number of additional parameters too. Here's an example:

    struct A {
        A(service_ptr<B> b);

        string s;
    };
    
    // ...
    
    container->callback([](service_ptr<B> b, string s){
        auto a = make_service<A>(b);
        a.s = s;
        
        return a;
    });
    
    // ...
    
    auto myA = container->service<A>(string{"the string s"});
    
Additional parameters with callback only are type strict. In this example, the `string{ ... }` was required in order to call the right callback. If the parameter is a string, then a string is required, and a char literal wont do it.

    // this won't work
    auto myA = container->service<A>("the string s");
    
You can define multiple callbacks for a type. You can see this like overloading a function.
You cannot use callbacks with different values.

If the callback with the right types is not found, the container will throw and exception. Please take in consideration that this should not happen.

## invoke
The `invoke` method of the container can have some additional parameter to forward to the function.
Take this function for example:

    void someFunc(service_ptr<A> a, string test) {
        // ...
    }

You can use invoke like this:

    container->invoke(someFunc, "this is a test!");

The container will call `someFunc` with the service `A` and the string `"this is a test!"`. With invoke, type are not strict as seen with callbacks. It will simply forward them the the function.