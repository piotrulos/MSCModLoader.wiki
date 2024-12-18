# AddDropDownList Method


Add DropDown List



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static <a href="T_MSCLoader_SettingsDropDownList">SettingsDropDownList</a> AddDropDownList(
	string settingID,
	string name,
	string[] arrayOfItems,
	int defaultSelected = 0,
	Action OnSelectionChanged = null,
	bool visibleByDefault = true
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/Settings.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  String</dt><dd>unique settings ID</dd><dt>  String</dt><dd>Name of the dropdown list</dd><dt>  String[]</dt><dd>array of items that will be displayed in list</dd><dt>  Int32  (Optional)</dt><dd>default selected Index ID (default 0)</dd><dt>  Action  (Optional)</dt><dd>Action when item is selected</dd><dt>  Boolean  (Optional)</dt><dd>Visible by default (default=true)</dd></dl>

#### Return Value
<a href="T_MSCLoader_SettingsDropDownList">SettingsDropDownList</a>  
SettingsDropDownList

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
