# PopupSetting.AddDropDownList Method 
 

Add DropDown List to popup menu (int [array index] value returns on confirm)

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
public void AddDropDownList(
	string settingID,
	string name,
	string[] arrayOfItems,
	int defaultSelected = 0
)
```


#### Parameters
&nbsp;<dl><dt>settingID</dt><dd>Type: System.String<br />unique settings ID</dd><dt>name</dt><dd>Type: System.String<br />Name of the dropdown list</dd><dt>arrayOfItems</dt><dd>Type: System.String[]<br />array of items that will be displayed in list</dd><dt>defaultSelected (Optional)</dt><dd>Type: System.Int32<br />default selected Index ID (default 0)</dd></dl>

#### Return Value
Type: <br />SettingsDropDownList

## See Also


#### Reference
<a href="T_MSCLoader_PopupSetting">PopupSetting Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />