# Mandarine Query Language (MQL)
Mandarine Query Language is part of [Mandarine's ORM](https://github.com/mandarineorg/mandarinets/wiki/Mandarine-ORM) & works along with Mandarine's repositories. Mandarine uses a lexical processor that transforms the name of a method into a database query.  
Where
```
findByAirlineAndPassengerName(airline: string, passengerName: string)
```
will be
```
SELECT * FROM table WHERE airline = $1 AND passengerName = $2

$1 = airline parameter
$2 = passengerName parameter
```
MQL also allows you to write custom queries with the decorator `@CustomQuery` [(Click here to see more)](https://github.com/mandarineorg/mandarinets/wiki/Mandarine-ORM#custom-query)
***
## Under the hood
1. _MQL_ uses a proxy that connects your abstract repository to a class inside mandarine's engine, this class will process your queries without you having to write code or consults on your the side of your application. This process of including your repository's class inside mandarine's ORM proxy is called **Proxy**.  
2. Inside the proxy, a lexical processor is found. This lexical processor will read & parse the methods of your repositories into readable and processable queries.
    1. If your needs require complex queries that mandarine cannot afford to interpret, it is possible to use custom queries by annotating your repository's method with `@CustomQuery` . An example will be shown below
***
### Essentials
#### Operators
- Operators are used to tell the lexical processor what type of operation is being requested.
    - As of May 22, 2020. MQL only supports **and** & **or** operators. More operators are planned to be released [(Click here to see more)](https://github.com/mandarineorg/mandarinets/issues/12)
#### Definers
- MQL uses keywords in order to identify what type of query will be executed.
    - `findAll`: Select all rows
    - `deleteAll`: Delete all rows in entity
    - `countAll`: Count all rows in entity
    - `findBy...`: Creates & executes a select query 
    - `countBy...`: Creates & executes a select count query
    - `existsBy...`: Creates & executes a verification statement
    - `deleteBy...`: Creates & executes a delete query
- MQL allows you to save data in the database through the use of the method `save` [(Click here to see declaration)](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/orm-core/repository/mandarineRepository.ts#MandarineRepository)
    - `save` takes one argument which will be your model.
***
### Naming conventions
1. **Do** use camel case  
2. **Do not** use underscores, or other characters that may affect readability.
3. The names of your columns **must** match the name of your parameter in your repository method. Otherwise, query execution will fail.
***
### Platforms
MQL & Mandarine's ORM only offer support for:
1. PostgreSQL

#### Alternatives
Alternatively you can create your own database client through the use of mandarine components and inject it as you need it. Since Mandarine does not offer support for all database clients at the moment, creating your own implementation is possible & using mandarine built-in technologies for that is possible.