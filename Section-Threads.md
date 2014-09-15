Thread Replies
---
As mentioned earlier in [another wiki page](https://github.com/Mostey/epvpapi/wiki/Sections#retrieving-threads) you can query the available threads of a section. What you could get from this are the thread properties but not the replies.

As of now, replies can be retrieved using the `SectionThread.Replies` function demonstrated below:

    foreach (var thread in Section.Main.Threads(session)) // get all threads of the main section
    {
        var replies = thread.Replies(session); // get all replies for every thread
        Console.WriteLine("Thread: " + thread.InitialPost.Title); // print the thread title to the screen
        foreach (var reply in replies)
        {
            // print the post creator (Sender) and the post content to the screen
            Console.WriteLine("Reply from {0}: {1}", reply.Sender.Name, reply.Content); 
        }
    }

The following `SectionPost` properties are currently implemented to be updated on execution:
* ID
* Date
* Title
* Content
* Sender.ID
* Sender.Name
* Sender.Title
* Sender.Ranks
* Sender.EliteGold
* Sender.TBMProfile.Ratings
* Sender.TBMProfile.Mediations (if turned on)
* Sender.JoinDate
* Sender.Posts
* Sender.ReceivedThanks

Besides the actual replies, this code also updates the mentioned properties of the `SectionThread.InitialPost` object which is referring to the post that originally started the `SectionThread`.

Please note that the code behind this is still maintained and improved. We know that the post contents do only contain plain-text responses so don't worry if images aren't returned. To manage quotes, code formattings and images, a new framework will be implemented soon that deals with these issues.





