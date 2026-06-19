# SetupFunction(Mod.Setup, Action, String) Method


Setup selected function for your mod



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.4.2.410

**C#**
``` C#
public void SetupFunction(
	<a href="T_MSCLoader_Mod_Setup">Mod.Setup</a> functionType,
	Action function,
	string customStatusText
)
```



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoader/Mod.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  <a href="T_MSCLoader_Mod_Setup">Mod.Setup</a></dt><dd>Function type</dd><dt>  Action</dt><dd>Your own function to execute that type</dd><dt>  String</dt><dd>Custom status text on loading progress bar (Only in OnNewGame, PreLoad, OnLoad, PostLoad)</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_Mod">Mod Class</a>  
<a href="Overload_MSCLoader_Mod_SetupFunction">SetupFunction Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
