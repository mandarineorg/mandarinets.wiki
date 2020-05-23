# Contents
- [Mandarine ORM](#mandarine-orm)
- [Basic Concepts](#concepts)
    - MQL (Mandarine Query Lenguage) [(Click here)](https://github.com/mandarineorg/mandarinets/wiki/Mandarine-Query-Language-(MQL))
    - Models
    - Repositores
    - Proxy methods
- [MQL](#mql)
    - [MQL Operators](#operators)
    - [MQL Definers](#definers)
    - [Custom Query](#custom-query)
    - [Naming a MQL method](#naming-a-mql-method)
- [Usage](#usage)
    - [Creating Models](#creating-models)
    - [Creating Repositories](#creating-repositories)
- [Essential Decorators](#essential-decorators)
    - `@Id`
    - `@GeneratedValue`
- [Examples](#examples)
***
# Mandarine ORM
An ORM is a system to manipulate data from a database programatically. There are many ORMs that you can adapt and use in Mandarine, although, Mandarine has its own built-in ORM framework that gives you a unique experience because of _Mandarine Query Language_ (MQL).
***
### Concepts
- Mandarine Query Language (MQL)
    - Mandarine Query Language or MQL [(See here)](https://github.com/mandarineorg/mandarinets/wiki/Mandarine-Query-Language-(MQL)) allows you to write database queries by using your method's name in your repository.
    - ```public findByAirline(airline: string)``` will be equal to ```SELECT * FROM table WHERE airline = $1```
    - Mandarine will use a proxy that will resolve all the methods found in your repository, this way you do not have to worry about writing any logic whatsoever.
- Models
    - A class that represents a table in your database, this class has columns (properties) and it will be used for your database to interact with your code and vice-versa.
- Repositories
    - An abstract class that contains your queries as well as predefined queries such as **save, findAll, deleteAll, countAll**
    - Repositories can contain custom queries or _MQL_ queries.
    - Repositories are Mandarine Components, but they are only used for database interaction purposes which means you **cannot** inject any object as you would in any other component (excluding manual components)
- Proxy Method
    - A proxy method is a hidden processor for one or more of your methods.
    - Mandarine uses a proxy method to write & execute your database queries in order to avoid writing this kind of code on your application's main layer.
    - Proxy methods are implemented behind mandarine repositories.
***
### MQL
### Operators
As of _May 22, 2020_, mandarine query language only supports the operators **and** & **or**. An issue for more keywords have been opened [(See here)](https://github.com/mandarineorg/mandarinets/issues/12)  

### Definers
As of _May 22, 2020_, mandarine query language only supports the definers **findAll, findBy, existsBy, countAll, countBy, save, deleteAll, deleteBy**. More definers could and will be added if needs for this are shown

### Custom Query
MQL allows you to have custom queries by using the annotation @CustomQuery on top of your repository's methods
```@CustomQuery(query: string, secure?: boolean)```
- `query`: Query to execute
- `secure`: whether the query has secured parameters such as **$1**, **$2**, ...
    - Default: True

### Naming a MQL method
- We do not recommend putting underscores for the name of your columns or other characters that may not be as readable.
- We do recommend using camel case for your columns' names.
- The name of your columns **must match** in the name of your repository's method & the parameters of it.
    - If this is not done properly, your query will fail when being executed.
***
### Mandarine Data Source
As of _May 22, 2020_, mandarine only supports one _native_ data source from your configuration's file. The ability to use two or more data sources in the same application is not expected anytime. You **can** create your own services & processor for database operations by using mandarine components.
### Mandarine Dialects
As of _May 22, 2020_, mandarine only supports **PostgreSQL** operations for both MQL & Mandarine built-in ORM. Support for MySQL is expected to be added in upcoming weeks [(See here)](https://github.com/mandarineorg/mandarinets/issues/13)
***
## Usage
***
### Creating models
Mandarine keeps a registry of the entities (Tables) you add to your application, this way, Mandarine can create these tables at _mandarine compile time_ & if you have added new columns to one or more entities, mandarine will create these new columns as well. This process saves you time & code since everything is processed inside mandarine's engine.  
- To declare an entity, you need to use the decorator _@Table_
     - `@Table({ name?: string, schema: string})`
          - `Target: class`
     - If name is not defined, the class name will be considered as the table's name.
Columns are declared using the decorator _@Column_  
     - Schema **must always** be defined
```
@Column({ 
            name?: string, // Default = property's key
            type?: Types // See more below
            unique?: boolean, // Default = false
            nullable?: boolean, // Default = true
            length?: number, // Default = 255
            precision?: number, // Default = 8
            scale?: number // Default 2
       })

# Target: Class field
```
- Configuration
    - `name`: Name of the column
    - `type`: The reference of a SQL type given by a mandarine internal enum [(See enum here)](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/orm-core/sql/types.ts). **Note** that if your current dialect does not recognize the indicated value, then the value will be set to character varying
         - If the type of the variable is: numeric, string, boolean. Mandarine will automatically read & detect its type
    - `unique`: Specifies whether the column will have an unique constraint
    - `nullable`: Specifies whether the column can be null
    - `length`: Specifies the length of the column (used in certain cases, such as when the column's type is character varying/varchar)
    - `precision`: Specifies the precision of a numeric character (used in certain cases, such as when the type is decimal)
    - `scale`: Specifies the scale of the numeric character (used in certain cases, such as when the type is decimal)

### Creating Repositories
As other components, a decorator is used to declare it.  
``` @Repository() ```  
``` Target: abstract class```
- Repositories must always extend _MandarineRepository_<**YourModel**> [(See more here)](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/orm-core/repository/mandarineRepository.ts#MandarineRepository)
    - _MandarineRepository is a generic class_ that takes one parameter in its constructor, this parameter should be your model's instance. Please refer to the example section in order to see this.
***
### Essential Decorators
- `@Id`
     - Declares that a column is a primary key.
- `@GeneratedValue({strategy: "SEQUENCE" | "MANUAL", manualHandler?: Function})`
     - Declares what strategy the table's primary key will use.
     - If `strategy` is _SEQUENCE_, then the column is assumed to be serial (auto-increment)
     - If `strategy` is _MANUAL_, then when an insert is invoked _through mandarine ORM_, the value will be generated by invoking `manualHandler`.
***
### Examples
**Config.json**
```
{
    "mandarine": {
        "dataSource": {
            "dialect": "postgresql",
            "data": {
                "host": "localhost",
                "port": 5432,
                "username": "postgres",
                "password": "Changeme1",
                "database": "mandarine"
            }
        }
    }
}  
```  

**testFile.ts**
```
@Table({ schema: "public" })
class Users {

    @Id()
    @GeneratedValue({strategy: "SEQUENCE"})
    @Column()
    public id: number;

    @Column()
    public firstname: string;

    @Column()
    public lastname: string;

    @Column()
    public country: string;

    constructor(firstname?: string, lastname?: string, country?: string) {
        this.firstname = firstname;
        this.lastname = lastname;
        this.country = country;
    }

}
```
Here we are declaring an entity that will have Users as name, it has 4 columns: id, firstname, lastname, country. The column _id_ has been annotated with ID, and GeneratedValue, meaning _id_ will be a primary key and its strategy is SEQUENCE/Auto-increment.  
**Note** that if your model has a constructor, **ALL** its parameters must be optional


***testFile.ts*** Part #2
```
@Repository()
abstract class usersRepository extends MandarineRepository<Users> {

    constructor() {
        super(Users);
    }
    
    public findByCountry(country: string) {}
    public findByFirstnameAndCountry(firstname: string, country: string) {}
    public countByCountry(country: string) {}
    public existsByLastname(lastname: string) {}

    @CustomQuery("SELECT * FROM public.users WHERE country = $1 AND firstname = 'Andres'")
    public myCustomQuery(country: string) {}
}
```
Here we are declaring our repository by extending it to MandarineRepository and by using its specified decorator.
**Note** that your repository must always have a `super` call in its constructor, specifying your model (Not initialized, just the reference to the class) as the value.
```
constructor() {
     super(MyModel);
}
```

***testFile.ts*** Part 3
```
@Controller()
export class MyController {

    @Inject()
    private repository: usersRepository;

    @GET('/add-people')
    public async handleAddPeople() {
        let user1 = new Users("Andres", "Pirela", "United States");
        let user2 = new Users("Anastasia", "Skymonov", "Russia");
        let user3 = new Users("Bill", "Gates", "United States");

        await this.repository.save(user1);
        await this.repository.save(user2);
        await this.repository.save(user3);

        return true;
    }

    @GET('/get-people-from-united-states')
    public async handleGetPeopleFromUnitedStates() {
        return await this.repository.findByCountry("United States");
    }

    @GET('/count-all')
    public async handleCountAll() {
        return await this.repository.countAll();
    }

    @GET('/count-russia')
    public async handleCountRussia() {
        return await this.repository.countByCountry("Russia");
    }

    @GET('/find-anastasia')
    public async handleFindAnastasia() {
        return await this.repository.findByFirstnameAndCountry("Anastasia", "Russia");
    }

    @GET('/exists-by-last-name')
    public async existsByLastname() {
        return await this.repository.existsByLastname("Gates");
    }

    @GET('/custom-query')
    public async customQueryHandler() {
        return await this.repository.myCustomQuery("United States");
    }
}
MandarineCore.setConfiguration('./config.json');
new MandarineMVC().run();
```
As shown before, we can see that we have a couple of endpoints to interact with our repository. The results are the following
```
# request http://127.0.0.1:4444/get-people-from-united-states ====> [{"id":1,"firstname":"Andres","lastname":"Pirela","country":"United States"},{"id":3,"firstname":"Bill","lastname":"Gates","country":"United States"}]
```
```
# request http://127.0.0.1:4444/count-all ===> 3
```
```
# request http://127.0.0.1:4444/count-russia ===> 1
```
```
# request http://127.0.0.1:4444/find-anastasia ===> [{"id":2,"firstname":"Anastasia","lastname":"Skymonov","country":"Russia"}]
```
```
# request http://127.0.0.1:4444/exists-by-last-name ===> true
```
```
# request http://127.0.0.1:4444/custom-query ===> [{"id":1,"firstname":"Andres","lastname":"Pirela","country":"United States"}]
```
***
### Final Notes
- the keyword "await" should be use for all repository methods.
- Mandarine ORM is still in development and it can be unstable.