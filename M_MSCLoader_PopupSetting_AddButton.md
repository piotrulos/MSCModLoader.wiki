# AddButton Method


Add button to popup menu (doesn't return anything on confirm)



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.3.356

**C#**
``` C#
public <a href="T_MSCLoader_SettingsButton">SettingsButton</a> AddButton(
	string name,
	Action onClick,
	<a href="T_MSCLoader_SettingsButton_ButtonIcon">SettingsButton.ButtonIcon</a> predefinedIcon = <a href="T_MSCLoader_SettingsButton_ButtonIcon">SettingsButton.ButtonIcon</a>.None,
	bool visibleByDefault = true
)
```



#### Parameters
<dl><dt>  String</dt><dd>Button name</dd><dt>  Action</dt><dd>Do something when button is clicked</dd><dt>  <a href="T_MSCLoader_SettingsButton_ButtonIcon">SettingsButton.ButtonIcon</a>  (Optional)</dt><dd>Add optional icon</dd><dt>  Boolean  (Optional)</dt><dd>Should this setting be visible by default</dd></dl>

#### Return Value
<a href="T_MSCLoader_SettingsButton">SettingsButton</a>  
SettingsButton

## See Also


#### Reference
<a href="T_MSCLoader_PopupSetting">PopupSetting Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
