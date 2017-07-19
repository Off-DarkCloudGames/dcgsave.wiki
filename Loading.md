Just as with saving there are 3 public methods available for loading through the API.  They are:
```
Load<T>(settings)
Load<T>(key,type)
Load<T>(key,type,settings)
```
Please see the settings section for parameter types.

### File Loading
Example:
```
using DGSave;

public void OnStart(){
  Hashtable settings = new Hashtable();
  settings.Add("key","justsomeint");
  settings.Add("type",LSTypes.Int);
  settings.Add("method",LSMethod.File);
  settings.Add("file","IAMSAVINGHERE.txt");

  int itemloaded = Load<int>(settings);

  Debug.Log("Item Loaded: "+itemloaded);
}
```

### PlayerPrefs Loading
Example:
```
using DGSave;

public void OnStart(){
  Hashtable settings = new Hashtable();
  settings.Add("key","justsomeint");
  settings.Add("type",LSTypes.Int);
  settings.Add("method",LSMethod.Prefs);

  int itemloaded = Load<int>(settings);

  Debug.Log("Item Loaded: "+itemloaded);
}
```

### Web Loading
Example:
```
using DGSave;

public void OnStart(){
  Hashtable settings = new Hashtable();
  settings.Add("key","justsomeint");
  settings.Add("type",LSTypes.Int);
  settings.Add("method",LSMethod.Web);
  settings.Add("wurl","http://localhost/form.php");
  settings.Add("wuser","myuser");
  settings.Add("wpass","somepassword");
  settings.Add("wident","User1");

  int itemloaded = Load<int>(settings);

  Debug.Log("Item Loaded: "+itemloaded);
}
```

### Resources Loading
_Not yet implemented_