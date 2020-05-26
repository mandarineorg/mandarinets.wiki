# HTTP Handlers
The @Controller component [(See more)](https://github.com/mandarineorg/mandarinets/wiki/Components) is made to handle all the desired HTTP requests through HTTP Routes.  
In this section, we will be covering the concepts needed to create Controllers & Routes.  

Note that only Controllers can handle HTTP requests as the _Mandarine MVC Starter_ **only** looks for the components declared as controllers. If a route is coded in a Service file, the route will not be read.

***
### Concepts
- Route
    - Where a HTTP request made by a client will go.
- HTTP Handlers
    - Methods created to handle specific routes. 
***
### HTTP Annotations
- ``` @RouteParam(name?: string) ```
    - ``` Target: Method parameter ```
    - It will bring the value of the param declared on the route path. This value comes from the request made by a client.
        - **Name** is ignored by default. If name is ignored, the route param key will be the argument's key. If you desire to have an argument's key different from the route param key, you can specify a **name** for this decorator   
- ``` @QueryParam(name?: string) ```
    - ``` Target: Method parameter ```
    - It will bring the value of the desired query parameter. This value comes from the URL a client has requested.
        - **Name** is ignored by default. If name is ignored, the query param key will be the argument's key. If you desire to have an argument's key different from the query param key, you can specify a **name** for this decorator.
- ``` @ServerRequestParam() ```
    - ``` Target: Method parameter ```
    - It will bring the all the information available from the request made by a client. 
        - Request injects a **Deno** native object known as ServerRequest [(Click here to see more)](https://doc.deno.land/https/deno.land/std@v1.0.0-rc1/http/server.ts#ServerRequest)
- ``` @RequestParam() ```
    - ``` Target: Method parameter ```
    - It will bring the all the information available from the request made by a client. 
        - Request injects a **Deno** native object known as Request [(Click here to see more)](https://doc.deno.land/https/deno.land/x/oak/request.ts#Request)
- ``` @ResponseParam() ```
    - ``` Target: Method parameter ```
    - It will bring the value from the response given by the server.
- ``` @Session() ```
    - ``` Target: Method parameter ```
    - It will bring the current session object in the request.
- ``` @CookieParam() ```
    - ``` Target: Method parameter ```
    - It will bring all the cookies available at the time of the response.
        - Cookie injects a **Deno** native object known as Cookies [(Click here to see more)](https://doc.deno.land/https/deno.land/std@v1.0.0-rc1/http/cookie.ts#Cookies)
- ``` @RequestBody() ```
    - ``` Target: Method parameter ```
    - It will bring the value from request's body.
        - RequestBody injects the equivalent to: _request.body()_ . Its type is unknown by default but you can define one for it in your method's arguments.
        - Mandarine will try to parse it when the content type of the body is **application/x-www-form-urlencoded** or **application/json** . If the content type is not one of those, the whole request body will be inject it instead.
- ```@Model() ```
    - ```Target: Method parameter```
    - it will inject Mandarine's template modeler [(See here for more information)](https://github.com/mandarineorg/mandarinets/wiki/Template-Engine#the-model-decorator)

**Note:** The HTTP Annotations are part of the mandarine DI built-in framework. While it is true only components can be injected at a mandarine framework level, the DI framework serves as a helper for the described annotations, this design makes them efficient & flexible. [(Click here to see more)](https://github.com/mandarineorg/mandarinets/wiki/Dependency-Injection)
***
### Examples

```
@Controller('/api')
export class Foo {
     
    @GET('/hello-world')
    public helloWorld(): string {
        return "Hello World";
    }

}
```
After compiling, your web server will have the endpoint `/api/hello-world`, when this endpoint gets requested, it will return `Hello World` as shown above.
***

```
@Controller('/api')
export class Foo {
     
    @GET('/sayHi/:personsName')
    public helloWorld(@RouteParam() personsName: string): string {
        return `Hello ${personsName}, welcome to Mandarine.TS`;
    }

}
```
In this example, your web server will have the endpoint `/api/sayHi` with a route param `:personsName`. When requesting this endpoint, we will get the following result:
```
# request http://localhost:4444/api/sayHi/Matthew
# response Hello Matthew, welcome to Mandarine.TS
```
***
```
@Controller()
export class Foo {
     
    @GET('/sayHi')
    public helloWorld(@QueryParam('name') personsName: string): string {
        return `Hello ${personsName}, welcome to Mandarine.TS`;
    }

}
```
In this example, we do not have a base route from the Controller Annotation. We have also removed the route param and we have added a query param. The result will be the following:
```
# request http://localhost:4444/sayHi?name=Andres
# return Hello Andres, welcome to Mandarine.TS
```