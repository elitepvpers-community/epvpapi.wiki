Please note that this section is meant for the user that is bound to the session (the logged-in authenticated user). Functions covered in this article are usually accessed through the `Session<TUser>.ConnectedProfile` property. If you wish to access the corresponding `User` object, use the `ProfileSession<TUser>.User` property which is a simple quick access reference to the `Session<TUser>.ConnectedProfile.User` property.

Avatars and User Pictures
-
You may update your avatar using the `Profile.SetAvatar` function as follows:

    session.ConnectedProfile.SetAvatar(Image.FromWeb(new Uri("http://i.epvpimg.com/mdDHb.jpg")));

This code downloads the image that is located at the specified `Uri` and uploads it as your avatar on elitepvpers.

And if you want to use an image located somewhere in the local filesystem, you'd want to go with this one:

    session.ConnectedProfile.SetAvatar(Image.FromFileSystem(@"my/path/to/my/img.jpg"));

Some people tend to remove their avatars instead of changing them to a new image, this is also supported and only requires one simple call:

    session.ConnectedProfile.RemoveAvatar();

***

Retrieving Private Messages
-
It is also possible to retrieve your private messages by specifying the message folder where the messages are stored. By default, the Inbox folder (`PrivateMessage.Folder.Received`) is queried but can be manually changed using either the other default folder (`PrivateMessage.Folder.Sent`) or by creating your very own `PrivateMessage.Folder` object in case you want to reference any storage folders created by yourself.

    var privateMessages = session.ConnectedProfile.GetPrivateMessages(PrivateMessage.Folder.Sent); 

For checking if there are any unread private messages, simply call the Linq `Where` extension method on the returned list and check for the `PrivateMessage.Unread` property:

    var unreadPrivateMessages = privateMessages.Where(message => message.Unread == true);

***

Get your listed, sold and bought Treasures
-
By using the `GetTreasures` function, retrieving the currently listed, sold and bought treasures associated to your user account is as easy as it gets:

    var treasures = session.ConnectedProfile.GetTreasures(Treasure.Query.SoldListed);

This will get you all treasures that your user account has listed or sold. You may also omit the query status in this case, since `Treasure.Query.SoldListed` is the default value for this parameter.

And if you just want the treasures you've bought, replace the `Treasure.Query.SoldListed` constant with the `Treasure.Query.Bought` constant and you should be good to go.

### Further usage
The function is declared as follows:  
`public List<Treasure> GetTreasures(Treasure.Query queryStatus = Treasure.Query.SoldListed, uint pageCount = 1, uint startIndex = 1)`

* queryStatus is the treasure status to query. Possible values are `Treasure.Query.SoldListed` for all listed and sold treasures as well as `Treasure.Query.Bought` for all bought treasures
* pageCount stands for the amount of pages to get treasures from. The higher this count, the more data will be generated and received
* startIndex is the index of the first page to parse. By default, this value is set to 1 representing the first treasure page

### Affected properties
Please note that not all properties will be updated, it really depends on which status you query. The treasure content for instance, is never updated since it is simply not given in the requested page. To update all properties, you should call the `Treasure.Update` function.

The following `Treasure` properties are affected:
* ID as `uint`
* Title as `string`
* Cost as `uint`
* Buyer as `User` (if `Treasure.Query.SoldListed` was passed) 
* Seller as `User` (if `Treasure.Query.Bought` was passed)
* Available as `bool`
