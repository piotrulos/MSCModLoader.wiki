# SaveLoad.DeserializeClass(*T*) Method 
 

Deserialize custom class from Unified save system

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public static T DeserializeClass<T>(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string valueID,
	bool encrypted = false
)
where T : new()

```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/SaveLoad.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Mod Instance</dd><dt>valueID</dt><dd>Type: System.String<br />ID of saved class</dd><dt>encrypted (Optional)</dt><dd>Type: System.Boolean<br />Was the data encrypted [Important!]</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Your class</dd></dl>

#### Return Value
Type: *T*<br />Your class

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />