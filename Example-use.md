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


