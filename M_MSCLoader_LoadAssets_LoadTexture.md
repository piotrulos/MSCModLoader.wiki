# LoadTexture Method


Load texture (*.dds, *.jpg, *.png, *.tga) from mod assets folder



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static Texture2D LoadTexture(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string fileName,
	bool normalMap = false
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/LoadAssets.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  <a href="T_MSCLoader_Mod">Mod</a></dt><dd>Mod instance.</dd><dt>  String</dt><dd>File name to load from assets folder (for example "texture.dds")</dd><dt>  Boolean  (Optional)</dt><dd>Normal mapping (default false)</dd></dl>

#### Return Value
Texture2D  
Returns unity Texture2D

## See Also


#### Reference
<a href="T_MSCLoader_LoadAssets">LoadAssets Class</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
