# LoadAssets.LoadOBJMesh Method 
 

**Note: This API is now obsolete.**

Load (*.obj) file from mod assets folder and return as Mesh

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
[<a href="https://docs.microsoft.com/dotnet/api/system.obsoleteattribute" target="_self">ObsoleteAttribute</a>("LoadOBJMesh is deprecated, please use AssetBundles instead.", 
	true)]
public static Mesh LoadOBJMesh(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> fileName
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/LoadAssets.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Mod instance.</dd><dt>fileName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />File name to load from assets folder (for example "beer.obj")</dd></dl>

#### Return Value
Type: Mesh<br />Returns unity Mesh

## See Also


#### Reference
<a href="T_MSCLoader_LoadAssets">LoadAssets Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />