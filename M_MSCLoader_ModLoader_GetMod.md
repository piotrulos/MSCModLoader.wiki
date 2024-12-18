# GetMod Method
<blockquote><strong>Note: This API is now obsolete.</strong></blockquote>




Get Mod class of modID



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
[ObsoleteAttribute("Proloader BS", true)]
public static <a href="T_MSCLoader_Mod">Mod</a> GetMod(
	string modID,
	bool ignoreEnabled = false
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/ModLoader.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  String</dt><dd>Mod ID of other mod to check (Case sensitive)</dd><dt>  Boolean  (Optional)</dt><dd>Include disabled mods [yes it's DUMB proloader variable name]</dd></dl>

#### Return Value
<a href="T_MSCLoader_Mod">Mod</a>  
Mod class

## See Also


#### Reference
<a href="T_MSCLoader_ModLoader">ModLoader Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
