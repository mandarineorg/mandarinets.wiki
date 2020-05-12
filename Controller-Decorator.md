# Controller Decorator
The controller decorator allows you to create a controller for web services which means, the controller decorator allows you to create routes on your web server started by _Mandarine MVC Framework Starter_ .  
Controllers are the only type of components that can handle web requests, trying to use routing annotations [(See more)](https://github.com/mandarineorg/mandarinets/wiki/Routing-Annotations) on components that **are not controllers** will have no effect.

***
### Syntax
``` @Controller(baseRoute?: string, name?: string) ```  
``` Target: Class ```

- baseRoute:
    - All the routes registered in the controller will have a base path (the controller's base route) in their url.
- name:
    - Name of the component. If your application has multiple controllers with the same class name, you need to manually specify different names, otherwise, the application will fail when compiling since Mandarine.TS cannot recognize multiple components with the same name.

***
### The @ResponseStatus annotation
If you desire to have a specific common response status when a HTTP request is made to the controller, you can use the _ResponseStatus_ annotation.  
The _ResponseStatus_ annotation will establish a common response status among all the routes under the controller.  

``` 
@Controller('/api')
@ResponseStatus(HttpStatusCode.ACCEPTED)
export class Boo {
     
    @GET('/hello-world')
    public helloWorld(): string {
        return "Hello World";
    }

}
```
The example above shows the use of ResponseStatus. When requesting to a controller endpoint covered by a common response status, the result will be the following
```
# request http://localhost:4444/api/hello-world
# return Hello World
# response code 202
``` 
***
### Examples
For more examples on how to use Controllers, please refer to the following [link](https://github.com/mandarineorg/mandarinets/wiki/HTTP-Handlers#examples)

