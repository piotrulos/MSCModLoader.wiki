# AddDropDownList Method


Add DropDown List to popup menu (int [array index] value returns on confirm)



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.3.356

**C#**
``` C#
public <a href="T_MSCLoader_SettingsDropDownList">SettingsDropDownList</a> AddDropDownList(
	string settingID,
	string name,
	string[] arrayOfItems,
	int defaultSelected = 0,
	Action onValueChanged = null,
	bool visibleByDefault = true
)
```



#### Parameters
<dl><dt>  String</dt><dd>unique settings ID</dd><dt>  String</dt><dd>Name of the dropdown list</dd><dt>  String[]</dt><dd>array of items that will be displayed in list</dd><dt>  Int32  (Optional)</dt><dd>default selected Index ID (default 0)</dd><dt>  Action  (Optional)</dt><dd>Do something when value is changed</dd><dt>  Boolean  (Optional)</dt><dd>show dropdown list by default (default true)</dd></dl>

#### Return Value
<a href="T_MSCLoader_SettingsDropDownList">SettingsDropDownList</a>  
SettingsDropDownList

## See Also


#### Reference
<a href="T_MSCLoader_PopupSetting">PopupSetting Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
