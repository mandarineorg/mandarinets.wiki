# Sessions
Sessions are a way to store data for individual users. Sessions can be used across multiple pages. The purposes of using sessions may vary, but the common use cases of it are: _Store whether a user is logged in, Store the ID of a user if it is logged in, store general data of a user._  
The main reason to use sessions is to maintain the state of a variable across the web application.
***
### How do sessions work in Mandarine
Every time your web applications receives a request, Mandarine will verify if there is a specific cookie which holds the session id, and if the cookie is missing, Mandarine will create a cookie with a new & unique session id and it will also inject a session object in the request (this object will hold the session information).

#### Where are sessions stored?
Sessions are stored in a session container. By default, Mandarine has a session container that stores all the sessions in Memory **(not meant for production)**.  
You can create your own implementation of the session storage container by creating a class that **implements** [SessionStore (Click here to see more)](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/security-core/sessions/sessionInterfaces.ts)  
By creating your own implementation of **_SessionStore_**, you will be able to override where the sessions are stored, this means, you will be able to define the behavior you would like.  
If you would like to see the default implementation of **_SessionStore_**, please refer to [this file](https://raw.githubusercontent.com/mandarineorg/mandarinets/master/main-core/mandarine-native/sessions/mandarineDefaultSessionStore.ts).
***
### Session Container
The session container handles the initialization of the session system [(See interface)](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/security-core/sessions/sessionInterfaces.ts#SessionContainer).
- `cookie`
    - `cookie.path` Specifies the value for the path of the session cookie. By default, this is set to `'/'`
    - `cookie.httpOnly` Specifies whether the cookie will be visible in the javascript. By default, this is set to `false`
    - `cookie.secure` Specifies if the session cookie is secure.
    - `cookie.maxAge` Forces the cookie to expire in the specified amount of time.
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
    - Defines the Session Store object. This will be used to process all the sessions. It is an implementation of [SessionStore](https://doc.deno.land/https/raw.githubusercontent.com/mandarineorg/mandarinets/master/security-core/sessions/sessionInterfaces.ts#SessionStore) as described above.
***

### Defining my own _SessionContainer_
