# Components

Mandarine Components are objects with specific functionalities. Components are part of the built-in [DI Framework](https://github.com/mandarineorg/mandarinets/wiki/Dependency-Injection) . Each component type is declared in different ways, and they will perform differently.

When a component is declared, it is added to the DI container in order for it to be used by another components.

***
### Component Types
At the moment, there are 4 types of components:
- Controller [(See more)](https://github.com/mandarineorg/mandarinets/wiki/Controller-Decorator)
    - HTTP requests are handled in this type of component. It is the **only** type of component that can handle the creation of web services & it is the only type of component that **cannot** be injected.
- Component
    - It is used to declare a new dependent object and it is added to the DI container. They can be injected and they can contain dependencies in its constructor or properties. If the component has dependencies, they will be resolved the DI Factory.
- Service , Configuration
    - They are a specialization of a regular component and they do not provide any behavior. Service & Configuration components are only used for design and standards purposes in order to keep SOLID principles. 

Please refer to the links above for more information.
***
### Component's name
When a component is declared, its default name will be the name of the target class. Components **must not have** the same name, otherwise the _DI container_ [(See more)](https://github.com/mandarineorg/mandarinets/wiki/Dependency-Injection#concepts) will fail.  
If your application has multiple component classes that have the same name, it is possible to manually change the component's name. All component decorators have the option to establish the desired name.
***
### Syntax
- Controller [(See more)](https://github.com/mandarineorg/mandarinets/wiki/Dependency-Injection#concepts)
    - `@Controller(baseRoute?: string, name?: string)`
- Component
    - `@Component(name?: string)`
- Service
    - `@Service(name?: string)`
- Configuration
    - `@Configuration(name?: string)`


