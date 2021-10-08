# Settings.AddCheckBoxGroup Method 
 

Add checkbox group (radio buttons) to settings menu Can execute action when its value is changed.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_SettingsCheckBoxGroup">SettingsCheckBoxGroup</a> AddCheckBoxGroup(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> settingID,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> name,
	<a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_self">bool</a> value = false,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> group = null,
	<a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">Action</a> onValueChanged = null
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Your mod instance</dd><dt>settingID</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Unique settings ID for your mod</dd><dt>name</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Name of the setting</dd><dt>value (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_self">System.Boolean</a><br />Default Value for this setting</dd><dt>group (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Group name (all checkboxes should have same group)</dd><dt>onValueChanged (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">System.Action</a><br />Function to execute when checkbox value change</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_SettingsCheckBoxGroup">SettingsCheckBoxGroup</a><br />SettingsCheckBoxGroup

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />