Currently there are 3 public save methods available throughout the API.  They are as follows:
```
Save(settings)
Save<T>(key,data,settings)
Save<T>(key,type,method,settings)
```
Please see the settings section for parameter types.

### ### File Saving
Example:
```
using DGSave;

public void OnStart(){  
  int itemtosave = 23;

  Hashtable settings = new Hashtable();
  settings.Add("data",itemtosave);
  settings.Add("key","justsomeint");
  settings.Add("type",LSTypes.Int);
  settings.Add("method",LSMethod.File);
  settings.Add("file","IAMSAVINGHERE.txt");

  Save(settings);
}
```

### ### PlayerPrefs Saving

Example:
```
using DGSave;

public void OnStart(){  
  int itemtosave = 23;

  Hashtable settings = new Hashtable();
  settings.Add("data",itemtosave);
  settings.Add("key","justsomeint");
  settings.Add("type",LSTypes.Int);
  settings.Add("method",LSMethod.Prefs);

  Save(settings);
}
```

### ### Web Saving

Example:
```
using DGSave;

public void OnStart(){  
  int itemtosave = 23;

  Hashtable settings = new Hashtable();
  settings.Add("data",itemtosave);
  settings.Add("key","justsomeint");
  settings.Add("type",LSTypes.Int);
  settings.Add("method",LSMethod.Web);
  settings.Add("wurl","http://localhost/form.php");
  settings.Add("wuser","myuser");
  settings.Add("wpass","somepassword");
  settings.Add("wident","User1");

  Save(settings);
}
```