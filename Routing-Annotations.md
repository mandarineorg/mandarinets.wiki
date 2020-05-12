# Routing Annotations
The routing annotations work along with Controllers [(See)](https://github.com/mandarineorg/mandarinets/wiki/Components) & HTTP Handlers [(See)](https://github.com/mandarineorg/mandarinets/wiki/HTTP-Handlers).

The routing annotations handle the creation of endpoints in the web server.

Routing annotations **must only be put** on top of HTTP Handler methods. This behavior cannot be changed.  
If a routing annotation _is not_ on top of a HTTP handler method, the HTTP handler will be useless since the route will not be created.

***

- ```@GET(route: string, options: RoutingOptions) ```
    - ```Target: Method```
    - Creates a routing context for GET requests to the specific route.
- ```@POST(route: string, options: RoutingOptions) ```
    - ```Target: Method```
    - Creates a routing context for POST requests to the specific route.
- ```@PUT(route: string, options: RoutingOptions) ```
    - ```Target: Method```
    - Creates a routing context for PUT requests to the specific route.
- ```@HEAD(route: string, options: RoutingOptions) ```
    - ```Target: Method```
    - Creates a routing context for HEAD requests to the specific route.
- ```@DELETE(route: string, options: RoutingOptions) ```
    - ```Target: Method```
    - Creates a routing context for DELETE requests to the specific route.
- ```@PATCH(route: string, options: RoutingOptions) ```
    - ```Target: Method```
    - Creates a routing context for PATCH requests to the specific route.
- ```@OPTIONS(route: string, options: RoutingOptions) ```
    - ```Target: Method```
    - Creates a routing context for OPTIONS requests to the specific route.
***
# Examples
Examples available [here](https://github.com/mandarineorg/mandarinets/wiki/HTTP-Handlers#examples)