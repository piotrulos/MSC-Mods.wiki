## How to check if shop catalog is installed
```cs
public override void OnLoad()
{
//(...)
    if (GameObject.Find("Shop for mods") != null)
    {
        //Shop Catalog is installed (Call anything related to catalog here)
    }
    else
    {
        //Shop catalog is not installed
    }
}
```
## How to Add item to catalog
Remember to add **ModsShop.dll** as a reference  
**Warning:** **DO NOT** use `using ModsShop;` on top of your file, because when Shop Catalog is not installed your mod will just fail to load (because of missing dll).   
```cs
GameObject productGameObject; //Your product GameObject
public override void OnLoad()
{
//(...)
    if (GameObject.Find("Shop for mods") != null)
    {
        productGameObject.SetActive(false); //Set this product to not active
        //Shop for mods is installed get ModsShop.ShopItem component now (to variable called shop)
        ModsShop.ShopItem shop;
        shop = GameObject.Find("Shop for mods").GetComponent<ModsShop.ShopItem>();
        //Create product
        ModsShop.ProductDetails myProduct = new ModsShop.ProductDetails
        {
            productName = "My Product", //Name of your product
            multiplePurchases = false, //Can this item be purchased more that once
            productCategory = "My Category", //Category of your product (currently has no effect)
            productIcon = myIcon, //Icon for your product (optional)
            productPrice = 4250 //Price of your product
        };
        //Add This product to shop
        shop.Add(this, myProduct, ModsShop.ShopType.Teimo, FunctionToExectute, productGameObject);
    }
//(...)
}
public void FunctionToExectute(ModsShop.PurchaseInfo item)
{
    //What to do after purchashe
}
```

## How to handle purchase
This example uses product added in above code   
```cs
public void FunctionToExectute(ModsShop.PurchaseInfo item)
{
    //transform your product to one of spawn Loacations
    item.gameObject.transform.position = ModsShop.TeimoSpawnLocation.desk;
    //Set object to active
    item.gameObject.SetActive(true);
    //IF item can be purchased more than once, you can instantiate that object.
    //to read how much someone purchased use item.qty;
}
```