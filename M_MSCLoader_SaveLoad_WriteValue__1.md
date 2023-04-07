# SaveLoad.WriteValue(*T*) Method (Mod, String, HashSet(*T*))
 

Write HashSet to save file

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public static void WriteValue<T>(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string valueID,
	HashSet<T> value
)

```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/SaveLoad.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Mod Instance</dd><dt>valueID</dt><dd>Type: System.String<br />unique ID under this value will be saved</dd><dt>value</dt><dd>Type: System.Collections.Generic.HashSet(*T*)<br />HashSet to save</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>value type</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a><br /><a href="Overload_MSCLoader_SaveLoad_WriteValue">WriteValue Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />