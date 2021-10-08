# LoadAssets.LoadOBJ Method 
 

**Note: This API is now obsolete.**

Load (*.obj) file from mod assets folder and return as GameObject

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
[<a href="https://docs.microsoft.com/dotnet/api/system.obsoleteattribute" target="_self">ObsoleteAttribute</a>("LoadOBJ is deprecated, please use AssetBundles instead.", 
	true)]
public static GameObject LoadOBJ(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> fileName,
	<a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_self">bool</a> collider = true,
	<a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_self">bool</a> rigidbody = false
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/LoadAssets.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Mod instance.</dd><dt>fileName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />File name to load from assets folder (for example "beer.obj")</dd><dt>collider (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_self">System.Boolean</a><br />Apply mesh collider to object</dd><dt>rigidbody (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_self">System.Boolean</a><br />Apply rigidbody to object to affect gravity (don't do it without collider)</dd></dl>

#### Return Value
Type: GameObject<br />Returns unity GameObject

## See Also


#### Reference
<a href="T_MSCLoader_LoadAssets">LoadAssets Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />