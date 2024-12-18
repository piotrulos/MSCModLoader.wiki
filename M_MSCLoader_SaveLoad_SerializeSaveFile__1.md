# SerializeSaveFile&lt;T&gt; Method


Serialize custom save class to custom file (see example) Call Only in <a href="M_MSCLoader_Mod_OnSave">OnSave()</a>



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static void SerializeSaveFile<T>(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	T saveDataClass,
	string fileName
)

```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/SaveLoad.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  <a href="T_MSCLoader_Mod">Mod</a></dt><dd>Mod Instance</dd><dt>  T</dt><dd>Your class</dd><dt>  String</dt><dd>Name of the save file</dd></dl>

#### Type Parameters
<dl><dt /><dd>Your class</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
