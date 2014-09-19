There are currently 2 classes involved that are representing the data model of an elitepvpers user: `User` being the base class and `PremiumUser`, the advanced version which is used for representing users that subscribed to the premium abonnement.


Ranks
-
Straight within the `User` class, the `Rank` class contains data about the different user groups. We implemented several properties for default user ranks that are part of the system. If new ranks will be added somewhere in the future that is not contained in this library, you'd just create your own `Rank` object as follows:

    var futureRank = new Rank("Future Rank Name", "futurerank.png", Rights.PrivateForumAccess);

For iterating through the different ranks an user has, just use the `IEnumerable<Rank>` property `User.Ranks` as follows:

    User mostey = new User("Mostey", 467410);
    mostey.Update(session);

    foreach (var rank in mostey.Ranks)
        Console.WriteLine(String.Format("Name: {0} - AccessRights: {1} - Badge URL: {2}", rank.Name, rank.AccessRights, rank.Path));

The code above will iterate through all ranks of the user _Mostey_ and output some information about them. Note the call on `mostey.Update(session)` which is required to update all information available. Otherwise, `mostey.Ranks` would never contain entries.

***

User lookup - Search users by name
-
For searching users by name, you may use the static `User.Search` function as follows:

    var matchingUsers = User.Search(session, "Mostey");

The above sample code will perform a search request and return all users that contain the letters `Mostey` in any way and store the unique user id into the returned objects.

***

Available features for logged-in users (Profiles)
=
Please note that this section is meant for users bound to the session that are usually accessed through the `ProfileSession<TUser>.ConnectedProfile`. They are not implemented in the `User` class since they wouldn't make sense there.

Avatars and User Pictures
-
You may update your avatar using the `Profile.SetAvatar` function as follows:

    session.ConnectedProfile.SetAvatar(Image.FromWeb(new Uri("http://i.epvpimg.com/mdDHb.jpg")));

The code downloads the `Image` that is located at the specified `Uri` and uploads it as your avatar on elitepvpers.

And if you want to use an image located somewhere in the local filesystem, you'd want to go with this one:

    session.ConnectedProfile.SetAvatar(Image.FromFileSystem(@"my/path/to/my/img.jpg"));

Some people tend to remove their avatars instead of changing them to a new image, this is also supported and only requires one simple call:

    session.ConnectedProfile.RemoveAvatar();

***

Retrieving Private Messages
-
It is also possible to retrieve your private messages by specifying the message folder where the messages are stored. By default, the Inbox folder (`PrivateMessage.Folder.Received`) is queried but can be manually changed using either one of the other default folders (`PrivateMessage.Folder.Sent`) or by creating your very own `PrivateMessage.Folder` object in case you've created any storage folders.

    List<PrivateMessage> privateMessages = session.ConnectedProfile.GetPrivateMessages(PrivateMessage.Folder.Sent); 

For checking if there are any unread private messages, simply call the Linq `Where` extension method on the returned list and check for the `PrivateMessage.Unread` property:

    var unreadPrivateMessages = privateMessages.Where(message => message.Unread == true);

