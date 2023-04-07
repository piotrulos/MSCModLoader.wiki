# SaveLoad.SerializeClass(*T*) Method 
 

Serialize custom class under custom ID in Unified save system

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public static void SerializeClass<T>(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	T saveDataClass,
	string valueID,
	bool encrypt = false
)

```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/SaveLoad.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Mod Instance</dd><dt>saveDataClass</dt><dd>Type: *T*<br />Your class</dd><dt>valueID</dt><dd>Type: System.String<br />ID of saved class</dd><dt>encrypt (Optional)</dt><dd>Type: System.Boolean<br />encrypt data</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Your class</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />