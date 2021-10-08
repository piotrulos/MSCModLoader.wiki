# Settings.AddCheckBox Method (Mod, Settings, String)
 

Add checkbox to settings menu with group, only one checkbox can be set to true in this group

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static void AddCheckBox(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	<a href="T_MSCLoader_Settings">Settings</a> setting,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> group
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Your mod instance</dd><dt>setting</dt><dd>Type: <a href="T_MSCLoader_Settings">MSCLoader.Settings</a><br />Your settings variable</dd><dt>group</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Unique group name, same for all checkboxes that will be grouped</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="Overload_MSCLoader_Settings_AddCheckBox">AddCheckBox Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />