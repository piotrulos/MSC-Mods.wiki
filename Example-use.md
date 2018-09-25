## How to check if shop catalog is installed
```cs
void OnLoad()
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