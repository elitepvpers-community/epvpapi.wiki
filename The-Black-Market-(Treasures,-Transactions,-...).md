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



