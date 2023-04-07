# ModLoader.GetModConfigFolder Method 
 

**Note: This API is now obsolete.**

[Obsolete] Change to GetModSettingsFolder()

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Rename to GetModSettingsFolder(), config is old unused name", 
	true)]
public static string GetModConfigFolder(
	<a href="T_MSCLoader_Mod">Mod</a> mod
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/ModLoader.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Your mod Class.</dd></dl>

#### Return Value
Type: String<br />Path to your mod config folder

## See Also


#### Reference
<a href="T_MSCLoader_ModLoader">ModLoader Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />