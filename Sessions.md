Session
===
Write your own functions and class wrappers using the `Session` class providing basic IO HTTP POST/GET functions

    var session = new Session();
    Response res = session.Get("http://www.elitepvpers.com/forum/");
    string responseContent = res.ToString();

### Updating session information
Sometimes when posting data on elitepvpers sites, you will need to provide a valid security token which stored in a javascript container. This container is available on each site and is updating on every page refresh. You will need to update your session frequently when using your own functions and wrappers since nearly all requests are requiring the latest valid token in order to be processed.

***

ProfileSession
===
For binding a specific `User` to a `Session`, the `ProfileSession` class can be used. You'll need to provide the usertype as template parameter.

### Creating the session and binding the user

    User mosti = new User("Mostey", 467410);
    var session = new ProfileSession<User>(mosti, "mySecretMd5Hash"); // in case the md5 hash of the password is provided, the session will automatically try to login
    // call session.Valid; for checking if the login was successful and if the session is valid for further usage
    // ...
    session.Destroy();

***