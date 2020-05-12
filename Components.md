# Components

Mandarine Components are objects with specific functionalities. Components are part of the built-in [DI Framework](https://github.com/mandarineorg/mandarinets/wiki/Dependency-Injection) . Each component type is declared in different ways, and they will perform differently.

When a component is declared, it is added to the DI container in order for it to be used by another components.

***

At the moment, there are 4 types of components:
- Controller
    - HTTP requests are handled in this type of component. It is the **only** type of component that can handle the creation of web services & it is the only type of component that **cannot** be injected.
- Component
    - It is used to declare a new dependent object and it is added to the DI container. They can be injected and they can contain dependencies in its constructor or properties. If the component has dependencies, they will be resolved the DI Factory.
- Service , Configuration
    - They are a specialization of a regular component and they do not provide any behavior. Service & Configuration components are only used for design and standards purposes in order to keep SOLID principles. 

Please refer to the links above for more information.

