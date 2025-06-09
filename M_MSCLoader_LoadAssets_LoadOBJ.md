# LoadOBJ Method
<blockquote><strong>LoadOBJ is deprecated, please use AssetBundles instead.</strong></blockquote>




Load (*.obj) file from mod assets folder and return as GameObject



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.3.356

**C#**
``` C#
[ObsoleteAttribute("LoadOBJ is deprecated, please use AssetBundles instead.", 
	true)]
public static GameObject LoadOBJ(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string fileName,
	bool collider = true,
	bool rigidbody = false
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoader/LoadAssets.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  <a href="T_MSCLoader_Mod">Mod</a></dt><dd>Mod instance.</dd><dt>  String</dt><dd>File name to load from assets folder (for example "beer.obj")</dd><dt>  Boolean  (Optional)</dt><dd>Apply mesh collider to object</dd><dt>  Boolean  (Optional)</dt><dd>Apply rigidbody to object to affect gravity (don't do it without collider)</dd></dl>

#### Return Value
GameObject  
Returns unity GameObject

## See Also


#### Reference
<a href="T_MSCLoader_LoadAssets">LoadAssets Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
