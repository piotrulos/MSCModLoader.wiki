# PopupSetting.AddButton Method 
 

Add button to popup menu (doesn't return anything on confirm)

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
public void AddButton(
	string name,
	Action onClick,
	<a href="T_MSCLoader_SettingsButton_ButtonIcon">SettingsButton.ButtonIcon</a> predefinedIcon = <a href="T_MSCLoader_SettingsButton_ButtonIcon">SettingsButton.ButtonIcon</a>.None
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: System.String<br />Button name</dd><dt>onClick</dt><dd>Type: System.Action<br />Do something when button is clicked</dd><dt>predefinedIcon (Optional)</dt><dd>Type: <a href="T_MSCLoader_SettingsButton_ButtonIcon">MSCLoader.SettingsButton.ButtonIcon</a><br />Add optional icon</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_PopupSetting">PopupSetting Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />