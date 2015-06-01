Kangaru will use std::shared_ptr by default for all services. You can specify which type of pointer you want for a specific service.

# Unique pointers
Sometime it's preferable to deal with unique ownership. You can make a non-single service unique by making the Service struct extending from the Unique struct. It look like this:

    namespace kgr {
    
    template<> struct Service<A> : NoDependencies, Unique {};
    
    }

Now the service `A` can be used with unique_ptr.

    unique_ptr<A> myA = container->service<A>();

# Raw pointers
When you are working with legacy code, you may not want to change all pointers to smart pointers. That's why the container can work with raw pointers. To make a service raw, you may extends the `Raw` struct. It look something like this:

    namespace kgr {
    
    template<> struct Service<A> : NoDependencies, Raw {};
    template<> struct Service<B> : NoDependencies, Single, Raw {};
    
    }

Please note that single service can be raw too. However, with single services only the container will continue to manage to pointer and deletes it when the container goes out of scope.
With non-single service, you will be the owner of the newly constructed service and you will have to delete it manually.
You may use your service `A` and `B` like this:
    
    struct B {
        B(A* _a) : a{_a} {};
    
        ~B() {
            // we are the owner of a. We must delete it to free the memory.
            delete a;
        }
    private:
        A* a;
    };
    
    void main() {
        auto container = make_container();
        
        A* myA = container->service<A>();
        B* myb = container->service<B>();
        
        // the container will delete the instance of B itself, since B is single
        // the container can't keep track of non single services
        // we have to delete myA ourself
        delete myA;
    }

## The `make_service` function
This function is a template function that act just as `make_shared`, `make_unique` or `new`. it build and return the service with it's right type of pointer. You can use it like this:

    // make_service<C> is equivalent to make_shared<C>. If we change to pointer type to unique or raw,
    // this line would be equivalent to make_unique<C> or new C.
    auto myC = make_service<C>(container->service<A>());

## The `service_ptr` type
This type is an alias to the right type of pointer. If the service is unique, it will be a unique_ptr. If the service is raw, it would be equivalent to a pointer to the service. In other cases, it's a shared_ptr. You can use it like this:

    // service_ptr<A> is equivalent to shared_ptr<A> is this case.
    // if A is configured as unique, service_ptr will become unique_ptr instead of a shared.
    service_ptr<A> myA = container->service<A>();