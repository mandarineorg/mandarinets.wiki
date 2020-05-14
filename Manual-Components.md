# Manual components
Manual components are a concept of the mandarine DI built-in framework [(See more)](https://github.com/mandarineorg/mandarinets/wiki/Dependency-Injection) . They allow the developer to use the DI system for third-party libraries or classes that are not meant to be a _mandarine component_ [(See more)](https://github.com/mandarineorg/mandarinets/wiki/Components).  
Manual components are easy to set up, but in order to understand the whole process, we highly recommend you to read our [Dependency Injection System](https://github.com/mandarineorg/mandarinets/wiki/Dependency-Injection) and our documentation of [Mandarine Components](https://github.com/mandarineorg/mandarinets/wiki/Components)
***
### Declaration
Manual components _should be_ declared on _@Configuration_ components for design purposes, but there is not any real limitation that can stop you from declaring them in other recognizable mandarine components.
***
### Examples
```
export class ManualInjectionService {

    public name: string;

    constructor(name: string) {
        this.name = name;
    }

    public helloWorld(): string {
        return `hello ${this.name}`;
    }

}

@Service()
export class Service1 {

    @Inject()
    public service: ManualInjectionService;

    public getResult(): string {
        return this.service.helloWorld();
    }
}

@Configuration()
export class MainConfig {

    @Injectable()
    public ManualInjectionService() {
        return new ManualInjectionService("Andres");
    }

}
```
Explanation: In our configuration component, we have declared _ManualInjectionService_ which returns an object **that is not** a mandarine valid component. Injectable handles the transition from non-valid component to valid by creating a component context inside the _DI Container_. When Service1 manually uses @Inject for a type known as ManualInjectionService, the DI container will get the pre-initialized component. When _Service1.getResult()_ is invoked, it will return `hello Robert`.  
**Note** The method on which the decorator @Injectable will be placed **must have** the same name of the object's type that will be injected.  
**Note** Manual components as well as any other component can be injected in the constructor of a class.