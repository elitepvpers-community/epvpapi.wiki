You may send private messages using the `PrivateMessage` class. There are some criterias in order to send messages without being prompted to enter a captcha.
The criterias are:
* More than 20 posts 
* OR the Premium rank
* OR the elite*gold Trader rank

In case you are not authorized to send messages (by not passing the criterias), you will get an exception of type `InsufficientAccessException`.

***

Sending a Private Message
-

    ...
    PrivateMessage msg = new PrivateMessage(new User("Mostey"), "Hi!", "Title");
    msg.Send(session);

You may only send messages to users whom you got the name from. Since the profile ID is not used for transmitting messages, sending won't work if you just have the recipients profile IDs.

***

Updating an existing Private Message
-

    ...
    PrivateMessage msg = new PrivateMessage(124234552);
    msg.Update(session);
    string content = msg.Content;
    string title = msg.Title;
    User sender = msg.Sender;

Currently you can get 3 pieces of information through updating:
* Content
* Title
* User who send the message (Sender)

We are probably going to extend the retrieving of additional information if needed.

***

Reporting an existing Private Message
-

Reporting private messages is possible and operates just as you'd report the message when clicking on the report button and entering the reason.

    ...
    PrivateMessage msg = new PrivateMessage(124234552);
    msg.Report(session, "He instulted me!");

***

Retrieving all available Private Messages
-

Session users are able to retrieve their private messages by specifying the message folder where the messages are stored. By default, the Inbox folder (`PrivateMessage.Folder.Received`) is queried but can be manually changed using either one of the other default folders (`PrivateMessage.Folder.Sent`) or by creating your very own `PrivateMessage.Folder` object in case you've created any storage folders.

    List<PrivateMessage> privateMessages = session.User.GetPrivateMessages(session, PrivateMessage.Folder.Sent); 

For checking if there are any unread private messages, simply call the Linq `Where` extension method on the returned list and check for the `PrivateMessage.Unread` property:

    var unreadPrivateMessages = privateMessages.Where(message => message.Unread == true);