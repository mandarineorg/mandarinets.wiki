# Sessions
Sessions are a way to store data for individual users. Sessions can be used across multiple pages. The purposes of using sessions may vary, but the common use cases of it are: _Store whether a user is logged in, Store the ID of a user if it is logged in, store general data of a user._  
The main reason to use sessions is to maintain the state of a variable across the web application.
***
### How do sessions work in Mandarine
Every time your web applications receives a request, Mandarine will verify if there is a specific cookie which holds the session id, and if the cookie is missing, Mandarine will create a cookie with a new & unique session id and it will also inject a session object in the request (this object will hold the session information).

#### Where are sessions stored?
Sessions are stored in a session container. By default, Mandarine has a session container that stores all the sessions in Memory **(not meant for production)**.  
You can create your own implementation of the session storage container by creating a class that **implements** [SessionStore (Click here to see more)](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/security-core/mandarine-security.ns.ts#MandarineSecurity.Sessions.SessionStore)  
By creating your own implementation of **_SessionStore_**, you will be able to override where the sessions are stored, this means, you will be able to define the behavior you would like.  
If you would like to see the default implementation of **_SessionStore_**, please refer to [this file](https://raw.githubusercontent.com/mandarineorg/mandarinets/master/main-core/mandarine-native/sessions/mandarineDefaultSessionStore.ts).
***
### Session Container
The session container handles the initialization of the session system [(See interface)](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/security-core/mandarine-security.ns.ts#MandarineSecurity.Sessions.SessionContainer).
- `cookie`
    - `cookie.path` Specifies the value for the path of the session cookie. By default, this is set to `'/'`
    - `cookie.httpOnly` Specifies whether the cookie will be visible in the javascript. By default, this is set to `false`
    - `cookie.secure` Specifies if the session cookie is secure.
    - `cookie.maxAge` Forces the cookie to expire in the specified amount of time.
- `keys`
    - Specifies an array of keys to sign the cookies related to the sessions.
    - At least one value must be entered. If `keys` contains multiple values, only the first element will be used to sign, while all the elements will be used to verify the signature.
- `sessionPrefix`
    - Specifies the prefix of the session name for the session cookie. By default, this is set to `mandarine-session`
- `genId`
    - Specifies the method to be used in order to generate a unique Id. By default, this is set to a mandarine internal method.
- `resave`
    - Forces the session to be saved back in the session store, even when no modifications were made to it. If you want to avoid the use of unnecessary processes, set this to `false`. By default, this is set to `false`
- `rolling`
    - Forces the session cookie to reset its expiration time every time there is a request.
- `saveUninitialized`
    - Forces the session to be saved in the session store when it is new and it has not been initialized.
        - A session is new & uninitialized when it has not been modified after its creation.
- `store`
    - Defines the Session Store object. This will be used to process all the sessions. It is an implementation of [SessionStore](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/security-core/mandarine-security.ns.ts#MandarineSecurity.Sessions.SessionStore) as described above.
***

### Defining my own _SessionContainer_
Please read the documentation of Manual Components before continuing. [Read here](https://github.com/mandarineorg/mandarinets/wiki/Manual-Components).  
To define your own session container you will need to create a manual component inside a configuration component. 
The method of your manual component **must be called** "_getSessionContainer_". Refer to the following example for a deeper explanation.  
```
@Configuration()
export class ConfigClass {

    @Injectable()
    public getSessionContainer() {
        return {
            rolling: true,
            store: new MySessionStoreImpl()
        };
    }

}
```
**Note** that all the values from your [SessionContainer object](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/security-core/mandarine-security.ns.ts#MandarineSecurity.Sessions.SessionContainer) that are ignored, will be set to their default values.
***
### Using Sessions.
In the following example, we will be looking at how to use sessions in a controller.
```
@Controller()
class TestController {

    @GET('/session-counter')
    public helloWorld(@Session() session: any): string {
        if(session.times == undefined) session.times = 0;
        else session.times = session.times + 1;

        return `Times = ${session.times}`;
    }

}

new MandarineMVC().run();
```
In the shown example, we adding +1 to _session.times_, the result of this is the following
```
# request#1 http://localhost:4444/session-counter =====> Times = 0
# request#2 http://localhost:4444/session-counter =====> Times = 1
# request#3 http://localhost:4444/session-counter =====> Times = 2
# request#4 http://localhost:4444/session-counter =====> Times = 3
```
