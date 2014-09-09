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

### Getting started with sessions
You should be aware of how we implemented the `ProfileSession<TUser>` class since other classes and functions expect certain properties that are contained by the `ProfileSession<TUser>` class:

Basically, we got a property named `ConnectedProfile` of type `ProfileSession<TUser>.Profile` which is used for modelling the currently logged-in user that is bound to the session. Meaning, the session contains cookies and other information (such as the security token) for this particular user. Most functions expect an `User` object when interacting with users. Since every connected profile got their associated user, you can get that object using the `ProfileSession<TUser>.ConnectedProfile.User` property. We also provided a shortcut if you don't need the exclusive `Profile` functions that can be accessed through the property `ProfileSession<TUser>.User`.

If you are looking for functions that require you to be the logged-in user, the `ProfileSession<TUser>.Profile` class is the first place to look for. Why? Because they wouldn't make any sense when used in a generic way, as it was implemented before.

***

Extensions and custom implementations
---
You may write your own functions and class wrappers using the `Session` class providing basic IO HTTP POST/GET functions:

    var session = new Session();
    Response res = session.Get("http://www.elitepvpers.com/forum/");
    string responseContent = res.ToString();

#### Updating session information
Sometimes when posting data on elitepvpers sites, you will need to provide a valid security token which is stored in a javascript container. This container is available on each site and is updating on every page refresh. You will need to update your session frequently when using your own functions and wrappers since nearly all requests are requiring the latest valid token in order to be processed.


