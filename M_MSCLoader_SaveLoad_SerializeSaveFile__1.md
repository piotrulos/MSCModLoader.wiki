# SaveLoad.SerializeSaveFile(*T*) Method 
 

Serialize custom save class (see example) Call Only in <a href="M_MSCLoader_Mod_OnSave">OnSave()</a>

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static void SerializeSaveFile<T>(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	T saveDataClass,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> fileName
)

```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/SaveLoad.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Mod Instance</dd><dt>saveDataClass</dt><dd>Type: *T*<br />Your class</dd><dt>fileName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Name of the save file</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Your class</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />