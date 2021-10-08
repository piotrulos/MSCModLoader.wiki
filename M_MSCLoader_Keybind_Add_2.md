# Keybind.Add Method (Mod, String, String, KeyCode, KeyCode)
 

Add a keybind.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_Keybind">Keybind</a> Add(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> id,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> name,
	KeyCode key,
	KeyCode modifier
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Keybind.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />The instance of your mod.</dd><dt>id</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />The ID of the Keybind (Used only once in your mod).</dd><dt>name</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />The name of the Keybind that will be displayed.</dd><dt>key</dt><dd>Type: KeyCode<br />The KeyCode the user will press.</dd><dt>modifier</dt><dd>Type: KeyCode<br />The modifier KeyCode the user will have to press.</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_Keybind">Keybind</a><br />Keybind

## See Also


#### Reference
<a href="T_MSCLoader_Keybind">Keybind Class</a><br /><a href="Overload_MSCLoader_Keybind_Add">Add Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />