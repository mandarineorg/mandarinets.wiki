# Contents
- [Dependency Injection](#dependency-injection)
- [DI & HTTP Handlers](di--http-handlers)
- [Basic Concepts](#concepts)
    - DI Container
    - DI Factory
    - DI Container Resolver
- [Considerations](#consider)
- [Inject Decorator](#inject-decorator)
- [Example](#example)

***

# Dependency Injection
Dependency Injection (DI), is an important design pattern. Mandarine has its own DI framework built-in, which is used to increase efficiency, readability, and modularity.

Dependencies are objects that a specific class may need to perform its function. Instead of programmatically initialize the needed objects, DI allows classes to ask for dependencies from external sources. These dependencies are also known as _Injectables_

In Mandarine, the DI framework can only inject _Mandarine Components_ [(See more)](https://github.com/mandarineorg/mandarinets/wiki/Components)

If a component has dependencies in its constructor, they will be resolved by the DI Factory.  
Manual Injection is available.

***
### DI & HTTP Handlers 
As it is described above, only mandarine components can be injected. Although, the mandarine DI built-in framework serves as a helper and interpreter for certain decorators such as @RouteParam, @QueryParam, @Request, and other HTTP Decorators [(See more here)](https://github.com/mandarineorg/mandarinets/wiki/HTTP-Handlers).
***
### Concepts
- DI Container
    - The Dependency Injection Container handles the registration of all injectable objects across the application. The DI Container will be requested by the DI Factory and DI Container Resolver.
- DI Factory
    - The Dependency Injection Factory handles the objects located inside the constructor of a component. the DI Factory will inject the proper values without human interaction in the process of initialization.
- DI Container Resolver
    - The Dependency Injection Container Resolver handles all the manual injections.
***

### Consider

Dependencies are added to the DI Container & injected **at compile time**. This behavior cannot be changed.

***
### Inject Decorator
``` @Inject(injectableObject?: any) ```  
``` target: Class Property, HTTP Handler parameter ```  

The Inject decorator handles the manual injection of an object. It is part of the Mandarine DI Framework.  

Note that this decorator has an optional parameter (**injectableObject**) but this one **should only be used** on arguments of HTTP handlers [(See more here)](https://github.com/mandarineorg/mandarinets/wiki/HTTP-Handlers). If _injectableObject_ is used in regular parameters, injection request will not be read nor executed.


***

### Example

For our example purposes, we will consider Service1, Service2, Service3 as our Injectables

```
@Service()
class Service1 {
    public fooNumber: number = 123;
}

@Service()
class Service2 {
    constructor(private readonly service1: Service1) {
    }

    public getFooNumber(): string {
        return `Your foo number is ${this.service1.fooNumber}`;
    }
}

@Service()
class Service3 {
    
    @Inject()
    private readonly service2: Service2;

    public helloWorld(): string {
        return this.service2.getFooNumber();
    }
}
```
Explanation: Service1 has the @Service() annotation which will make Service1 available for future injections. Service2 has a constructor where Service1 is _requested_ but _**never initialized**_ . Finally, Service3 has a manual injection on the class property _service2_ . The _DI Factory_ along with the _DI Container Resolver_ will read and initialize all the dependencies in order to make them available for use.  

The use cases of this may vary, one common use is to use Injectable objects in a HTTP Controller.
