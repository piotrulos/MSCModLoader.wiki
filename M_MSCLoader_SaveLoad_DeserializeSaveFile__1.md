# DeserializeSaveFile&lt;T&gt; Method


Deserialize custom save class to custom file (see example)



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static T DeserializeSaveFile<T>(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string fileName
)
where T : new()

```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/SaveLoad.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  <a href="T_MSCLoader_Mod">Mod</a></dt><dd>Mod Instance</dd><dt>  String</dt><dd>Name of the save file</dd></dl>

#### Type Parameters
<dl><dt /><dd>Your save class</dd></dl>

#### Return Value
T  
Deserialized class

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
