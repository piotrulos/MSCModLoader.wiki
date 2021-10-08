# Settings.AddButton Method (Mod, Settings, Color, Color, Color, Color, String)
 

Add button that can execute function.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static void AddButton(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	<a href="T_MSCLoader_Settings">Settings</a> setting,
	Color normalColor,
	Color highlightedColor,
	Color pressedColor,
	Color buttonTextColor,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> description = null
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Your mod instance</dd><dt>setting</dt><dd>Type: <a href="T_MSCLoader_Settings">MSCLoader.Settings</a><br />Your settings variable</dd><dt>normalColor</dt><dd>Type: Color<br />Button color</dd><dt>highlightedColor</dt><dd>Type: Color<br />Button color when highlighted</dd><dt>pressedColor</dt><dd>Type: Color<br />Button color when pressed</dd><dt>buttonTextColor</dt><dd>Type: Color<br />Text color on Button</dd><dt>description (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Short optional description for this button</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="Overload_MSCLoader_Settings_AddButton">AddButton Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />