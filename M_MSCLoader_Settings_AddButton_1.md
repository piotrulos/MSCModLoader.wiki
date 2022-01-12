# Settings.AddButton Method (Mod, String, String, Action, Color, Color)
 

Add button that can execute function.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.5.259

## Syntax

**C#**<br />
``` C#
public static void AddButton(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string settingID,
	string name,
	Action onClick,
	Color btnColor,
	Color buttonTextColor
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />your mod</dd><dt>settingID</dt><dd>Type: System.String<br />unique settings ID</dd><dt>name</dt><dd>Type: System.String<br />Text on the button</dd><dt>onClick</dt><dd>Type: System.Action<br />What to do when button is clicked</dd><dt>btnColor</dt><dd>Type: Color<br />Button background color</dd><dt>buttonTextColor</dt><dd>Type: Color<br />Button text color</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="Overload_MSCLoader_Settings_AddButton">AddButton Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />