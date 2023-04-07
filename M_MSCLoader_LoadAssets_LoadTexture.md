# LoadAssets.LoadTexture Method 
 

Load texture (*.dds, *.jpg, *.png, *.tga) from mod assets folder

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public static Texture2D LoadTexture(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string fileName,
	bool normalMap = false
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/LoadAssets.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Mod instance.</dd><dt>fileName</dt><dd>Type: System.String<br />File name to load from assets folder (for example "texture.dds")</dd><dt>normalMap (Optional)</dt><dd>Type: System.Boolean<br />Normal mapping (default false)</dd></dl>

#### Return Value
Type: Texture2D<br />Returns unity Texture2D

## See Also


#### Reference
<a href="T_MSCLoader_LoadAssets">LoadAssets Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />