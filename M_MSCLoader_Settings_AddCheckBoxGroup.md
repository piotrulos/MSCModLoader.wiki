# AddCheckBoxGroup Method


Add checkbox group (radio buttons) to settings menu Can execute action when its value is changed.



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static <a href="T_MSCLoader_SettingsCheckBoxGroup">SettingsCheckBoxGroup</a> AddCheckBoxGroup(
	string settingID,
	string name,
	bool value = false,
	string group = null,
	Action onValueChanged = null,
	bool visibleByDefault = true
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/Settings.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  String</dt><dd>Unique settings ID for your mod</dd><dt>  String</dt><dd>Name of the setting</dd><dt>  Boolean  (Optional)</dt><dd>Default Value for this setting</dd><dt>  String  (Optional)</dt><dd>Group name (all checkboxes should have same group)</dd><dt>  Action  (Optional)</dt><dd>Function to execute when checkbox value change</dd><dt>  Boolean  (Optional)</dt><dd>Visible by default (default=true)</dd></dl>

#### Return Value
<a href="T_MSCLoader_SettingsCheckBoxGroup">SettingsCheckBoxGroup</a>  
SettingsCheckBoxGroup

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
