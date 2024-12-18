# Add(Mod, String, String, KeyCode, KeyCode) Method


Add a keybind.



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
``` C#
public static <a href="T_MSCLoader_Keybind">Keybind</a> Add(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string id,
	string name,
	KeyCode key,
	KeyCode modifier
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/Keybind.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  <a href="T_MSCLoader_Mod">Mod</a></dt><dd>The instance of your mod.</dd><dt>  String</dt><dd>The ID of the Keybind (Used only once in your mod).</dd><dt>  String</dt><dd>The name of the Keybind that will be displayed.</dd><dt>  KeyCode</dt><dd>The KeyCode the user will press.</dd><dt>  KeyCode</dt><dd>The modifier KeyCode the user will have to press.</dd></dl>

#### Return Value
<a href="T_MSCLoader_Keybind">Keybind</a>  
Keybind

## See Also


#### Reference
<a href="T_MSCLoader_Keybind">Keybind Class</a>  
<a href="Overload_MSCLoader_Keybind_Add">Add Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
