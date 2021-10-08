# ModLoader.GetMod Method 
 

Get Mod class of modID

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_Mod">Mod</a> GetMod(
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> modID,
	<a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_self">bool</a> ignoreEnabled = false
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/ModLoader.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>modID</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Mod ID of other mod to check (Case sensitive)</dd><dt>ignoreEnabled (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_self">System.Boolean</a><br />Include disabled mods</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_Mod">Mod</a><br />Mod class

## See Also


#### Reference
<a href="T_MSCLoader_ModLoader">ModLoader Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />