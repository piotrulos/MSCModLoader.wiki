# AddButton(String, Action, Color, Color, SettingsButton.ButtonIcon, Boolean) Method


Add button that can execute function.



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static <a href="T_MSCLoader_SettingsButton">SettingsButton</a> AddButton(
	string name,
	Action onClick,
	Color btnColor,
	Color buttonTextColor,
	<a href="T_MSCLoader_SettingsButton_ButtonIcon">SettingsButton.ButtonIcon</a> predefinedIcon,
	bool visibleByDefault = true
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/Settings.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  String</dt><dd>Text on the button</dd><dt>  Action</dt><dd>What to do when button is clicked</dd><dt>  Color</dt><dd>Button background color</dd><dt>  Color</dt><dd>Button text color</dd><dt>  <a href="T_MSCLoader_SettingsButton_ButtonIcon">SettingsButton.ButtonIcon</a></dt><dd>Optional icon (predefined from list, icons that mscloader menu uses)</dd><dt>  Boolean  (Optional)</dt><dd>Visible by default (default=true)</dd></dl>

#### Return Value
<a href="T_MSCLoader_SettingsButton">SettingsButton</a>  
SettingsButton

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a>  
<a href="Overload_MSCLoader_Settings_AddButton">AddButton Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
