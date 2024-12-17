# SaveLoad.SaveGameObject Method 
 

**Note: This API is now obsolete.**

Save position and rotation of single gameobject to file (DO NOT loop this for multiple gameobjects) Call this in <a href="M_MSCLoader_Mod_OnSave">OnSave()</a> function

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Consider switching to SaveLoad.WriteValue or serializing custom class.", 
	true)]
public static void SaveGameObject(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	GameObject g,
	string fileName
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/SaveLoad.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Mod instance</dd><dt>g</dt><dd>Type: GameObject<br />Your GameObject to save</dd><dt>fileName</dt><dd>Type: System.String<br />Name of the save file</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />