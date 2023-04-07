# Settings.AddCheckBoxGroup Method 
 

Add checkbox group (radio buttons) to settings menu Can execute action when its value is changed.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_SettingsCheckBoxGroup">SettingsCheckBoxGroup</a> AddCheckBoxGroup(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string settingID,
	string name,
	bool value = false,
	string group = null,
	Action onValueChanged = null
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Your mod instance</dd><dt>settingID</dt><dd>Type: System.String<br />Unique settings ID for your mod</dd><dt>name</dt><dd>Type: System.String<br />Name of the setting</dd><dt>value (Optional)</dt><dd>Type: System.Boolean<br />Default Value for this setting</dd><dt>group (Optional)</dt><dd>Type: System.String<br />Group name (all checkboxes should have same group)</dd><dt>onValueChanged (Optional)</dt><dd>Type: System.Action<br />Function to execute when checkbox value change</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_SettingsCheckBoxGroup">SettingsCheckBoxGroup</a><br />SettingsCheckBoxGroup

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />