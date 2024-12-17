# Settings.AddDropDownList Method 
 

Add DropDown List

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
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

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>settingID</dt><dd>Type: System.String<br />unique settings ID</dd><dt>name</dt><dd>Type: System.String<br />Name of the dropdown list</dd><dt>arrayOfItems</dt><dd>Type: System.String[]<br />array of items that will be displayed in list</dd><dt>defaultSelected (Optional)</dt><dd>Type: System.Int32<br />default selected Index ID (default 0)</dd><dt>OnSelectionChanged (Optional)</dt><dd>Type: System.Action<br />Action when item is selected</dd><dt>visibleByDefault (Optional)</dt><dd>Type: System.Boolean<br />Visible by default (default=true)</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_SettingsDropDownList">SettingsDropDownList</a><br />SettingsDropDownList

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />