We implemented all shoutbox functions recently, you may post messages to a shoutbox channel and update it on the fly. There is also an update function for getting the latest data about additional information such as the top 10 chatters and the total amount of messages stored.

There are currently 2 static channels representing the global (generic) shoutbox channel and the English-only channel. Feel free to enhance them by yourself if there will be more someday.

**Please note that using the shoutbox functions requires access to the shoutbox (by subscribing to the premium membership, for example)**

Sending messages to a shoutbox channel
-

    Shoutbox.Global.Send(session, "Hi @Global channel");
    Shoutbox.EnglishOnly.Send(session, "Hi @English-only channel");

Updating channels and receiving the latest shouts
-

    Shoutbox.Global.Update(session);
    var kazaaShouts = Shoutbox.Global.Shouts.Where(shout => shout.User.Name == "Kazaaa");
    // kazaaShouts holds all shouts send by user Kazaaa
  
Getting the channel history
-

Each shoutbox channel got their own history. To retrieve the history, simply call the `Shoutbox.Channel.History` function. You may specify how many pages will be parsed and where to start, by default you will start from page 1 and parse 10 pages.

  List<Shout> historyShouts = Shoutbox.Global.History(session);
  
Please note that you will need to have **at least** a `PremiumUser` session to execute this function.

Updating the shoutbox
-

You may want to get generic information about the shoutbox:

    var mostey = new PremiumUser("Mostey", 467410);
    Shoutbox.Update(session);
    bool mosteyWithinTop10 = Shoutbox.TopChatter.Any(chatter => chatter.ID == mostey.ID); // returns true if user Mostey is one of the top 10 chatters
    uint totalMessagesStored = Shoutbox.MessageCount;
    uint totalMessagesDay = Shoutbox.MessageCountCurrentDay;
