# Settings.AddButton Method (String, Action, Color, Color, SettingsButton.ButtonIcon, Boolean)
 

Add button that can execute function.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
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

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: System.String<br />Text on the button</dd><dt>onClick</dt><dd>Type: System.Action<br />What to do when button is clicked</dd><dt>btnColor</dt><dd>Type: Color<br />Button background color</dd><dt>buttonTextColor</dt><dd>Type: Color<br />Button text color</dd><dt>predefinedIcon</dt><dd>Type: <a href="T_MSCLoader_SettingsButton_ButtonIcon">MSCLoader.SettingsButton.ButtonIcon</a><br />Optional icon (predefined from list, icons that mscloader menu uses)</dd><dt>visibleByDefault (Optional)</dt><dd>Type: System.Boolean<br />Visible by default (default=true)</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_SettingsButton">SettingsButton</a><br />SettingsButton

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="Overload_MSCLoader_Settings_AddButton">AddButton Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />