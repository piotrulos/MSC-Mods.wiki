Temporary simplified API.

### ModsShop.ShopType
Can be **Teimo** or **Fleetari** 
### ModsShop.TeimoSpawnLocation
Can be: **desk** (for small items), **floor** (for medium items), **outsideRamp** (for large items)   
### ModsShop.FleetariSpawnLocation
Can be: **desk** (for small items), **floor** (for medium items), **outside** (for large items)   
### ModsShop.ProductDetails
```cs
public Sprite productIcon; //Product icon in catalog (default null)
public string productName; //Product name in catalog
public string productCategory; //Product category in catalog (not implemented yet)
public float productPrice; //Product price in catalog
public bool multiplePurchases; //Can this item be pruchased more than once (default true)
```
### ModsShop.PurchaseInfo
```cs
public GameObject gameObject; //purchased object
public int qty; //how much someone purchased
```
### Add
```cs
Add(Mod mod, ProductDetails product, ShopType shopType, Action<PurchaseInfo> action, GameObject go)
```