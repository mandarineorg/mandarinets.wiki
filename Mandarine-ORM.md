# Mandarine ORM
An ORM is a system to manipulate data from a database programatically. There are many ORMs that you can adapt and use in Mandarine, although, Mandarine has its own built-in ORM framework that gives you a unique experience because of _Mandarine Query Language_ (MQL).
***
### Concepts
- Mandarine Query Language (MQL)
    - Mandarine Query Language or MQL allows you to write database queries by using your method's name in your repository.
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
***
### Examples
