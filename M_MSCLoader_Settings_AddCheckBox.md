# Settings.AddCheckBox Method 
 

Add checkbox to settings menu Can execute action when its value is changed.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_SettingsCheckBox">SettingsCheckBox</a> AddCheckBox(
	string settingID,
	string name,
	bool value = false,
	Action onValueChanged = null,
	bool visibleByDefault = true
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>settingID</dt><dd>Type: System.String<br />Unique settings ID for your mod</dd><dt>name</dt><dd>Type: System.String<br />Name of the setting</dd><dt>value (Optional)</dt><dd>Type: System.Boolean<br />Default Value for this setting</dd><dt>onValueChanged (Optional)</dt><dd>Type: System.Action<br />Function to execute when checkbox value change</dd><dt>visibleByDefault (Optional)</dt><dd>Type: System.Boolean<br />Visible by default (default=true)</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_SettingsCheckBox">SettingsCheckBox</a><br />SettingsCheckBox

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />