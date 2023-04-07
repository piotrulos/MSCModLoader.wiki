# SaveLoad.DeserializeSaveFile(*T*) Method 
 

Deserialize custom save class to custom file (see example)

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public static T DeserializeSaveFile<T>(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string fileName
)
where T : new()

```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/SaveLoad.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Mod Instance</dd><dt>fileName</dt><dd>Type: System.String<br />Name of the save file</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Your save class</dd></dl>

#### Return Value
Type: *T*<br />Deserialized class

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />