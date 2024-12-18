# SaveGameObject Method
<blockquote><strong>Note: This API is now obsolete.</strong></blockquote>




Save position and rotation of single gameobject to file (DO NOT loop this for multiple gameobjects) Call this in <a href="M_MSCLoader_Mod_OnSave">OnSave()</a> function



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
[ObsoleteAttribute("Consider switching to SaveLoad.WriteValue or serializing custom class.", 
	true)]
public static void SaveGameObject(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	GameObject g,
	string fileName
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/SaveLoad.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  <a href="T_MSCLoader_Mod">Mod</a></dt><dd>Mod instance</dd><dt>  GameObject</dt><dd>Your GameObject to save</dd><dt>  String</dt><dd>Name of the save file</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_SaveLoad">SaveLoad Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
