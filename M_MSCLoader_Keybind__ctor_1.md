# Keybind Constructor (String, String, KeyCode, KeyCode)
 

Constructor for Keybind

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public Keybind(
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> id,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> name,
	KeyCode key,
	KeyCode modifier
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Keybind.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />The ID of the Keybind (Used only once in your mod).</dd><dt>name</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />The name of the Keybind that will be displayed.</dd><dt>key</dt><dd>Type: KeyCode<br />The KeyCode the user will press.</dd><dt>modifier</dt><dd>Type: KeyCode<br />The modifier KeyCode the user will have to press.</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_Keybind">Keybind Class</a><br /><a href="Overload_MSCLoader_Keybind__ctor">Keybind Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />