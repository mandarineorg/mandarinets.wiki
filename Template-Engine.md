# Template Engine
Mandarine allows you to render templates in your web application in order to provide more functionality. Templates are usually a type of HTML file with code from the back-end involved, these files are rendered by an engine and displayed on the browser as valid & clean HTML content.  
Mandarine has adapted a [third-party view engine](https://github.com/gjuoun/view-engine) in order to work _natively_ with templates in your Mandarine Application.

***
### Supported templates
At the time Mandarine only supports template rendering for:
- [EJS](https://ejs.co/)
- [Handlebars](https://handlebarsjs.com/)  

**Note** Mandarine sets EJS as its default view engine
***
### Templates folder
Mandarine sets "./static/resources/templates" as the default value for the location of the templates. This can be translated to the _current directory where our application is running_ **+** /static/resources/templates
***
### Configuration
You can configure and set a new default view engine as well as a new templates folder by adding to your _configuration.json_ the property _templateEngine_ [(See more information here)](https://github.com/mandarineorg/mandarinets/wiki/Mandarine-Properties#main-structure)  

Example:  
```
{
    "mandarine": {
        "templateEngine": {
            "engine": "handlebars",
            "path": "./myfolder/mytemplates"
        }
    }
}
```
**Note** the `engine` property inside `templateEngine` needs to match one of the values for enum `Mandarine.MandarineMVC.TemplateEngine.Engines` [See here](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/mvc-framework/mandarine-mvc.ns.ts#MandarineMvc.Routing.TemplateEngine.Decorators.Engines)
***
### The @Render decorator
In order to make an endpoint _"renderable"_, you need to decorate your [HTTP handler method](https://github.com/mandarineorg/mandarinets/wiki/HTTP-Handlers) with the decorator `@Render`, this way, Mandarine will recognize your endpoint as something that has a template to be rendered at request time.  

```
@Render(template: string, 
options?: Mandarine.MandarineMVC.TemplateEngine.RenderingOptions, 
engine?: Mandarine.MandarineMVC.TemplateEngine.Engines)
```  

- `template`: Path of your template inside your templates folder **OR** template content.
- `options`
    - `manual`: Defines whether `template` is a file or a piece of code that represents a template. The default value is _**false**_
- `engine`: Defines the engine that will be used to render this template. The default value is defined in the configuration file as described above **or** _EJS_ if not default value is defined by the user.
***
### Accessing data from templates
In order to access to data from templates, your _HTTP handler_ that will render your template **must** return an object, this object will be accessible from your template & it will contain all the data your template will be using.

#### The @Model decorator
Mandarine provides a modeler for your template's data. The @Model decorator is part of the [HTTP Handler annotations](https://github.com/mandarineorg/mandarinets/wiki/HTTP-Handlers#http-annotations) and it will inject the class [_ViewModel_](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/mvc-framework/core/modules/view-engine/viewModel.ts).  
When using _ViewModel_ for your data modeler, your HTTP handler must return it.
***
### Examples
File **./static/resources/templates/mytemplate.html**:
```
<h2>Hello <%= data.name %> <%= data.lastname %></h2>
<small>Your current address is: <%= data.address.city %>, <%= data.address.state %>, <%= data.address.country %>. </small>
```

**MyApp.ts**
```
@Controller()
export class MyController {

    @GET('/path-template')
    @Render('mytemplate.html')
    public httpHandler(@Model() model: ViewModel) {

        model.setAttribute("data", {
            name: "Andres",
            lastname: "Pirela",
            address: {
                city: "New york",
                state: "NY",
                country: "United States"
            }
        });

        return model;
    }

    @GET('/manual-template')
    @Render(`<h2><%= name %></h2>`, { manual: true })
    public httpHandler2() {
        return {
            name: "Andres"
        };
    }

}

new MandarineMVC().run();
```
**Results**
```
# request http://127.0.0.1:4444/path-template
```
![](https://user-images.githubusercontent.com/60560109/82838234-8e220300-9e99-11ea-85d8-723334b939ce.png)

```
# request http://127.0.0.1:4444/manual-template
```
![](https://user-images.githubusercontent.com/60560109/82838235-8f533000-9e99-11ea-8d94-b566eada7441.png)