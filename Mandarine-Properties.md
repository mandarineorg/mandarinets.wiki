# Mandarine Properties
Mandarine has a configuration (or properties) file that allow the developer to add predefined values to the application. The properties file can be used for several cases: Credentials for a database, secrets, or just regular values your application may need are a few of the use cases.

***

### Main Structure
```
{
        [prop: string]: any,
        mandarine: {
            server: {
                host?: string,
                port: number,
                responseType?: MandarineMVC.MediaTypes
            } & any,
            templateEngine: {
                engine: Mandarine.MandarineMVC.TemplateEngine.Engines,
                path: string
            } & any,
            dataSource?: {
                dialect: Mandarine.ORM.Dialect.Dialects,
                data: {
                    host: string,
                    port?: number,
                    username: string,
                    password: string,
                    database: string,
                    poolSize?: number
                } & any
            } & any
        } & any
    }
```
*** 
### Customization
If mandarine's default property file is not enough for your requirements, you can use your own properties. In order to use your own properties, your property's type **must** extend to _Mandarine.Properties_ [(See here)](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/main-core/Mandarine.ns.ts#Mandarine.Global.ApplicationContext.MandarineCore.Defaults.Properties) which means you can _add_ values and _override_ values but you **cannot** change the structure of the default properties.  
After having your own properties, you can use a method _MandarineCore.setConfiguration_
```
MandarineCore.setConfiguration('./config.json');
```
***
### The @Value annotation
The @Value annotation allows you to bring & inject values from your properties.  
- Syntax: ``` @Value(key: string) ```
- Target: ``` Class properties ```

An example will be shown in the following block:
```
export class Foo {

    @Value('mandarine.server.port')
    public static hostPort: number;

    @Value('mandarine.server.host')
    public host: string;

}
```
As shown above, the @Value annotation can be used on static or non-static fields.

