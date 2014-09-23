Transactions
-
For retrieving your elite*gold transactions, the user-defined `SecretWord` is required. In order to be accessed by the system you need to specify your secret word first using the `session.User.TBMProfile.SecretWord.Value` property.

If the secret word has been rejected by the system, an `InvalidAuthenticationException` will be thrown.

### Retrieving recorded transactions
The library is capable of retrieving the recorded transactions for a given profile using the official TBM API. You are required to set your secret word in order to authenticate. Besides that, you can parse the recorded transactions of other users (= profiles) if you know their secret word.

You can choose whether to get all of your transactions, only received transactions or only sent transactions by providing the correct `Transaction.Query` flags.

    session.User.TBMProfile.SecretWord.Value = "mysecretword";
    foreach(var transaction in session.User.TBMProfile.GetTransactions(session, Transaction.Query.Received))
        Console.WriteLine(transaction.EliteGold);

This sample code will retrieve only the received transactions and print the amount of elite*gold involved to the screen. 
For retrieving only the sent transactions, use the `Transaction.Query.Sent` flags. If you want to retrieve all transactions, xor both flags: `Transaction.Query.Received | Transaction.Query.Sent`.

***

Treasures
-

### Creation
Treasures can be created using the `Treasure.Create` function providing a valid session:

    var treasure = new Treasure("Title", "Content", 500);
    treasure.Create(session);

The code above will remotely create the treasure with the settings given in the constructor.

### Deletion
If you are the seller of the treasure, you may delete it safely in case it wasn't purchased yet.
Simply call the `Treasure.Delete` function that requires a valid treasure id as follows:

    var treasure = new Treasure(555234);
    treasure.Delete(session);

Replace `555234` with your treasure id.

### Updating information
For updating a treasure, you can use the `Treasure.Update` function if you've provided the treasure id:

    var treasure = new Treasure(432423);
    treasure.Update(session);

Replace `432423` with your treasure id.

#### Affected properties
The following `Treasure` properties are currently implemented to be updated on execution:
* Title
* Content (if you're either the seller or buyer of this treasure, otherwise this will always be empty)
* Seller
* Buyer (if any)
* Cost
* CreationDate
* PurchaseDate (if available)


