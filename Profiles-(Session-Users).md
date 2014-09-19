Please note that this section is meant for the user that is bound to the session (the logged-in authenticated user). Functions covered in this article are usually accessed through the `ProfileSession<TUser>.ConnectedProfile` property. If you wish to access the corresponding `User` object, use the `ProfileSession<TUser>.User` property which is a simple link to the `ProfileSession<TUser>.ConnectedProfile.User` property.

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
