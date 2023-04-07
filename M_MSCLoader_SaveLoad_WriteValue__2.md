# SaveLoad.WriteValue(*TKey*, *TValue*) Method (Mod, String, Dictionary(*TKey*, *TValue*))
 

Write Dictionary to save file

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public static void WriteValue<TKey, TValue>(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string valueID,
	Dictionary<TKey, TValue> value
)

```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/SaveLoad.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Mod Instance</dd><dt>valueID</dt><dd>Type: System.String<br />unique ID under this value will be saved</dd><dt>value</dt><dd>Type: System.Collections.Generic.Dictionary(*TKey*, *TValue*)<br />Dictionary to save</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>Dictionary key</dd><dt>TValue</dt><dd>Dictionary value</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a><br /><a href="Overload_MSCLoader_SaveLoad_WriteValue">WriteValue Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />