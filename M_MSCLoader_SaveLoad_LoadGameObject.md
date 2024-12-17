# SaveLoad.LoadGameObject Method 
 

**Note: This API is now obsolete.**

Load position and rotation of single gameobject from file Call this AFTER you load your gameobject

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Consider switching to SaveLoad.ReadValue or deserializing custom class.", 
	true)]
public static void LoadGameObject(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string fileName
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/SaveLoad.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Mod instance</dd><dt>fileName</dt><dd>Type: System.String<br />Name of the save file</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />