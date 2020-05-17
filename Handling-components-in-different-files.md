# Handling components in different files
At the time, Mandarine does not have a built-in solution to catch all your components that may be divided across different folders & paths. In order to compile multiple files in Mandarine & Deno you need to include them in a single file.

### Subject to change

A CLI is current being developed in order to make this process automatic & easier. Please refer to our To-Do list [here](https://github.com/mandarineorg/mandarinets/wiki/TO-DO's).

### Example

_folder1/file1.ts_

```
@Controller()
export class TestController {

    @GET('/sayHi')
    public helloWorld(@QueryParam('name') personsName: string): string {
        return `Hello ${personsName}, welcome to Mandarine.TS`;
    }

}
```

_folder2/file2.ts_

```
@Controller()
export class TestController2 {

    @GET('/session-counter')
    public helloWorld(@Session() session: any): string {
        if(session.times == undefined) session.times = 0;
        else session.times = session.times + 1;

        return `Times = ${session.times}`;
    }

}
```

single-file.ts

```
import { TestController } from "./folder1/file1.ts";
import { TestController2 } from "./folder2/file2.ts";

// Declare your components inside the arrays
const Controllers = [TestController, TestController2];
const Services = [];
const Middleware = [];
const Configuration = [];

new MandarineMVC().run();
```
```
deno run --config tsconfig.json --allow-net single-file.ts
```

As shown in the example, you need to manually include all your files related to your web-application in a single file and then compile that single file. 
**Note** that this applies to every single component of your mandarine web-application. As shown above, services, middleware, and configuration components need also to be included.
