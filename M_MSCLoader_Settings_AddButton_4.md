# Settings.AddButton Method (Mod, String, String, Action, Color, Color)
 

Add button that can execute function.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static void AddButton(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> settingID,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> name,
	<a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">Action</a> onClick,
	Color btnColor,
	Color buttonTextColor
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />your mod</dd><dt>settingID</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />unique settings ID</dd><dt>name</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Text on the button</dd><dt>onClick</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">System.Action</a><br />What to do when button is clicked</dd><dt>btnColor</dt><dd>Type: Color<br />Button background color</dd><dt>buttonTextColor</dt><dd>Type: Color<br />Button text color</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="Overload_MSCLoader_Settings_AddButton">AddButton Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />