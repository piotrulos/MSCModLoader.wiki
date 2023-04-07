# SaveLoad.ReadValueAsDictionary(*TKey*, *TValue*) Method 
 

Read saved value as Dictionary

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public static Dictionary<TKey, TValue> ReadValueAsDictionary<TKey, TValue>(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string valueID
)

```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/SaveLoad.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Mod Instance</dd><dt>valueID</dt><dd>Type: System.String<br />ID of saved value</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>dictionary key</dd><dt>TValue</dt><dd>dictionary value</dd></dl>

#### Return Value
Type: Dictionary(*TKey*, *TValue*)<br />Your saved value

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />