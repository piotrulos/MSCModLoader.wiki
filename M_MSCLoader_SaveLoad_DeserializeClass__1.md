# DeserializeClass&lt;T&gt; Method


Deserialize custom class from Unified save system



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static T DeserializeClass<T>(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string valueID,
	bool encrypted = false
)
where T : new()

```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/SaveLoad.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  <a href="T_MSCLoader_Mod">Mod</a></dt><dd>Mod Instance</dd><dt>  String</dt><dd>ID of saved class</dd><dt>  Boolean  (Optional)</dt><dd>Was the data encrypted [Important!]</dd></dl>

#### Type Parameters
<dl><dt /><dd>Your class</dd></dl>

#### Return Value
T  
Your class

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
