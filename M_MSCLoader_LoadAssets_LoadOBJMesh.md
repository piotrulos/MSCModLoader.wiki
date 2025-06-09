# LoadOBJMesh Method
<blockquote><strong>LoadOBJMesh is deprecated, please use AssetBundles instead.</strong></blockquote>




Load (*.obj) file from mod assets folder and return as Mesh



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.3.356

**C#**
``` C#
[ObsoleteAttribute("LoadOBJMesh is deprecated, please use AssetBundles instead.", 
	true)]
public static Mesh LoadOBJMesh(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string fileName
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoader/LoadAssets.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  <a href="T_MSCLoader_Mod">Mod</a></dt><dd>Mod instance.</dd><dt>  String</dt><dd>File name to load from assets folder (for example "beer.obj")</dd></dl>

#### Return Value
Mesh  
Returns unity Mesh

## See Also


#### Reference
<a href="T_MSCLoader_LoadAssets">LoadAssets Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
