# Basic concepts
Mandarine has basic concepts & standards that you may need to understand in order to fully develop your web application on Mandarine.

***

- `MandarineMVC` class
    - After the declaration of all your components in one or multiple files, you need to include them in one single file. After that, you can start your Mandarine Server by executing `new MandarineMVC().run()` [(Click here for additional information)](https://github.com/mandarineorg/mandarinets/wiki/Mandarine-Properties#customization) on your last line.
    - The inclusion of multiple files is subject to change as we work on Mandarine's CLI.

- Mandarine compile time.
    - When running _`MandarineMVC.run()`_, Mandarine starts its internal compile process where it will inject all the necessary dependencies, initialize the declared routes, and attach the middleware you may have created. This process is known as Mandarine compile time.
    - Mandarine compile time is constantly being updated with new features & bug fixes.

- Mod.ts
    - Mandarine runs on **_Deno_** as it may have been shown before. This means, Mandarine contains a file called mod.ts [(Click here)](https://github.com/mandarineorg/mandarinets/blob/master/mod.ts) on the root of Mandarine's repository. _Mod.ts_ contains all the Mandarine's modules you are _likely_ to use.

- tsconfig.json [(Click here)](https://github.com/mandarineorg/mandarinets/blob/master/tsconfig.json)
    - Mandarine has a specific configuration its tsconfig.json file, you _may_ add new parameters to it, but you **may not** remove what Mandarine currently has.
    - If Mandarine's tsconfig.json file is not used, your application is likely to crash at typescript compile time.

***

### My first Mandarine application
Myfile.ts
```

@Controller('/api')
export class Boo {
     
    @GET('/hello-world')
    public helloWorld(): string {
        return "Hello World";
    }

}

new MandarineMVC().run();

```

Terminal:

```deno run --config tsconfig.json --allow-net Myfile.ts```

Request:

```
# request 127.0.0.1:4444/api/hello-world ==> Hello World
```

