For old (shop catalog) version please go to [[Example use (old catalog version)]]

# ModsShop
* 

## How to create product and display item
### Create Shop Item
```cs
CreateShopItem(Mod mod, string itemID, string itemName, float itemPrice, bool multiplePurchases, Action<Checkout> purchashedAction, GameObject itemObject, SpawnMethod spawnMehod)
```
This fuction creates shop item
* **mod** - your mod instance  
* **itemID** - create unique itemID for your product  
* **itemName** - item name, this name is displayed when you mouse over display item.  
* **itemPrice** - actual purchase price per signle item  
* **multiplePurchases** - can this item be bought more than once? (true/false)  
* **purchashedAction** - function that is executed after someone bought this item   
* **itemObject** - actual functional object to spawn after this item is bought   
* **spawnMehod** - how shop should spawn this item.   

#### SpawnMethod options for CreateShopItem
* **SpawnMethod.Instantiate** - whatever was put in **itemObject** will get Instantiated, so chosing this method you can just provide raw prefab as **itemObject**    
* **SpawnMethod.SetActive** - whatever was put in **itemObject** will be just "spawned" using "gameObject.SetActive(true)", only available if **multiplePurchases** is set to **false**   
* **SpawnMethod.Custom** - custom is total freedom, **itemObject** is ignored (you can set it to null) and do whatever you want in **purchashedAction** you can spawn something big outside shop, or just do a service, creativity is your limit.

#### More info
**CreateShopItem()** returns a **ItemDetails** that is required for **AddDisplayItem()**

### Add Display Item
```cs
AddDisplayItem(ItemDetails itemDetails, GameObject displayObject, SpawnMethod displayObjectSpawnMethod)
AddDisplayItem(ItemDetails itemDetails, GameObject displayObject, SpawnMethod displayObjectSpawnMethod, Vector3 rotation, int gap = 2)
```
This function creates a display item that is automatically put on shelf.   
* **itemDetails** - whatever you created using **CreateShopItem()**   
* **displayObject** - display object to put on shelf (more info below)   
* **displayObjectSpawnMethod** - how shop should spawn this item.  
* (optional) **rotation** - rotation eulerAngles correction for displayItem    
* (optional) **gap** - gap behind last item (there is default gaps between mods)

#### SpawnMethod options for AddDisplayItem
* **SpawnMethod.Instantiate** - whatever was put in **displayObject** will get Instantiated.
* **SpawnMethod.SetActive** - whatever was put in **itemObject** will be just "spawned" using "gameObject.SetActive(true)".
* **SpawnMethod.Custom** - Not used in AddDisplayItem().

#### More Info
**displayObject** can be anything to show your item on shelf, this object doesn't require anything special. Make sure it has no logic or physics attached.    
displayObject prefab should **only** contain **BoxCollider set as trigger** on root GameObject. Do not attach Rigidbody or custom MonoBehaviours to it, it's only for display and should be as performance friendly as possible.


  
