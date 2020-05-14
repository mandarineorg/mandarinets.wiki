# Sessions
Sessions are a way to store data for individual users. Sessions can be used across multiple pages. The purposes of using sessions may vary, but the common use cases of it are: _Store whether a user is logged in, Store the ID of a user if it is logged in, store general data of a user._  
The main reason to use sessions is to maintain the state of a variable across the web application.
***
### How do sessions work in Mandarine
Every time your web applications receives a request, Mandarine will verify if there is a specific cookie which holds the session id, and if the cookie is missing, Mandarine will create a cookie with a new & unique session id and it will also inject a session object in the request (this object will hold the session information).

#### Where are sessions stored?
