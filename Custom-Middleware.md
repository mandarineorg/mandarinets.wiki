# Middleware
The concept of Middleware allows you to define specific behaviors before & after a request. Think of it as HTTP interceptors.  
Middleware can have different use cases, the most common use cases are verifications.
In Mandarine, a middleware is considered a mandarine component, which means, it is part of the DI Container [(See more)](https://github.com/mandarineorg/mandarinets/wiki/Dependency-Injection#concepts) & it allows injections and flexibility as well as any other type of component.  
As well as the controller component [(See more here)](https://github.com/mandarineorg/mandarinets/wiki/Components#component-types), Middleware components have a special behavior which is based on the implementation of _MiddlewareTarget_.  
Middleware **must** extend the interface [MiddlewareTarget (See more here)](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/main-core/components/middleware-component/middlewareTarget.ts)
***
### How do they work under the hood?
After Middleware are declared and the Mandarine MVC Starter starts to run, Mandarine will request a list of all the declared middleware to the _DI Container_. From the DI container's response, Mandarine will add these components to a global environment in order to not have to request the DI container every time a HTTP request is made.  
When a HTTP request is made, Mandarine will get all the middleware that were registered at mandarine compile-time, and will test its _RegExp Route_ against the request route, if the result from the regular expression test is true, then Mandarine will execute _onPreRequest_ & _onPostRequest_ from the _MiddlewareTarget Interface_.
- `onPreRequest` will be executed before the request gets to the endpoint's method.
    - As shown on the interface documentation, this method returns a _boolean_ value. The reason behind this is to give the developer control over whether the request must continue.
        - If `onPreRequest` returns true, the endpoint's method will be executed & the post-request middleware will be called. If it returns false, the request will be cancelled, after the request's cancellation, the endpoint's method & its post-request middleware **will be unreachable**.
- `onPostRequest` will be executed after all the pre-request middleware related to the route have been called & the endpoint's method has been executed.  
**Note** `onPreRequest` **must** always return a boolean value, undefined or null values will result in fatal errors.
***
### Recommendation
The more middleware you add, the more calls Mandarine has to make every time there is an HTTP Request. Please avoid using unnecessary middleware. Adding many middleware could result in performance issues.
***
### Order of execution
At the moment, Mandarine does not have a way to recognize the order of execution for Middleware components. This means, Middleware will be loaded & executed randomly.
***
### Declaration
Middleware are declared by using the decorator @Middleware.  
- `@Middleware(regexRoute: RegExp, name?: string)`
***
### Examples
```
@Middleware(new RegExp('/api/*'))
export class Middleware1 implements MiddlewareTarget {

    public onPreRequest(@ResponseParam() response: any): boolean {
        // True = the request must continue, False = the request will stop
        console.log("onPreRequest()");
        return true;
    }

    public onPostRequest(): void {
        console.log("onPostRequest()");
    }
}

@Controller()
export class MyController {

    @GET('/api/helloWorld')
    public helloWorldApi() {
        return "Hello world from api endpoint";
    }

}

new MandarineMVC().run();
```
The shown example shows how a middleware is declared for all the routes that start with **/api**. The result is the following:
```
# request http://localhost:4444/api/helloWorld
# console: onPreRequest()
# response => Hello world from api endpoint
# console: onPostRequest()
```