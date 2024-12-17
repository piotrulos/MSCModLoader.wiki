# ModLoader.GetMod Method 
 

**Note: This API is now obsolete.**

Get Mod class of modID

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
[ObsoleteAttribute("Proloader BS", true)]
public static <a href="T_MSCLoader_Mod">Mod</a> GetMod(
	string modID,
	bool ignoreEnabled = false
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/ModLoader.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>modID</dt><dd>Type: System.String<br />Mod ID of other mod to check (Case sensitive)</dd><dt>ignoreEnabled (Optional)</dt><dd>Type: System.Boolean<br />Include disabled mods [yes it's DUMB proloader variable name]</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_Mod">Mod</a><br />Mod class

## See Also


#### Reference
<a href="T_MSCLoader_ModLoader">ModLoader Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />