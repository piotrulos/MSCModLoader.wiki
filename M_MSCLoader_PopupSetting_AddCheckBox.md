# AddCheckBox Method


Add checkbox to popup menu (bool value returns on confirm)



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.3.356

**C#**
``` C#
public <a href="T_MSCLoader_SettingsCheckBox">SettingsCheckBox</a> AddCheckBox(
	string settingID,
	string name,
	bool value = false,
	Action onValueChanged = null,
	bool visibleByDefault = true
)
```



#### Parameters
<dl><dt>  String</dt><dd>Unique settings ID for your mod</dd><dt>  String</dt><dd>Name of the setting</dd><dt>  Boolean  (Optional)</dt><dd>Default Value for this setting</dd><dt>  Action  (Optional)</dt><dd>Do something when value is changed</dd><dt>  Boolean  (Optional)</dt><dd>Should this setting be visible by default</dd></dl>

#### Return Value
<a href="T_MSCLoader_SettingsCheckBox">SettingsCheckBox</a>  
SettingsCheckBox

## See Also


#### Reference
<a href="T_MSCLoader_PopupSetting">PopupSetting Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
