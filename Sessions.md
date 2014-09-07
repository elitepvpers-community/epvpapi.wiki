Creating the Session
---
Creating a session is required for almost every single function in the library. By creating the session, you  provide login information that are used for logging into your elitepvpers account. Cookies get stored for further usage and are valid until you destroy the session.

#### Binding your account to the session
For binding your user account to a `Session`, the `ProfileSession` class can be used. You'll need to provide the usertype (currently either `User` or `PremiumUser` as template parameter).

    User mostey = new User("Mostey", 467410);
    var session = new ProfileSession<User>(mostey, "mySecretMd5Hash"); // in case the md5 hash of the password is provided, the session will automatically try to login
    // call session.Valid; for checking if the login was successful and if the session is valid for further usage
    // ...
    session.Destroy();


***

Extensions and custom implementations
---
You may write your own functions and class wrappers using the `Session` class providing basic IO HTTP POST/GET functions:

    var session = new Session();
    Response res = session.Get("http://www.elitepvpers.com/forum/");
    string responseContent = res.ToString();

#### Updating session information
Sometimes when posting data on elitepvpers sites, you will need to provide a valid security token which is stored in a javascript container. This container is available on each site and is updating on every page refresh. You will need to update your session frequently when using your own functions and wrappers since nearly all requests are requiring the latest valid token in order to be processed.


