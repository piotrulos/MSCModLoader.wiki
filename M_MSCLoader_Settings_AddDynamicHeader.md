# Settings.AddDynamicHeader Method 
 

Add dynamic Header, same as AddHeader but returns value, you can collapse/expand/change color of it from other settings.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_SettingsDynamicHeader">SettingsDynamicHeader</a> AddDynamicHeader(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string HeaderTitle,
	bool collapsedByDefault = false
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Your mod instance</dd><dt>HeaderTitle</dt><dd>Type: System.String<br />Title of your header</dd><dt>collapsedByDefault (Optional)</dt><dd>Type: System.Boolean<br />Header collapsed by default (optional default=false)</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_SettingsDynamicHeader">SettingsDynamicHeader</a><br />SettingsDynamicHeader

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />