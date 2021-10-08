# Settings.AddSlider Method (Mod, Settings, Int32, Int32, String[])
 

Add Slider, slider can execute action when its value is changed.

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static void AddSlider(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	<a href="T_MSCLoader_Settings">Settings</a> setting,
	<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">int</a> minValue,
	<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">int</a> maxValue,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a>[] textValues
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Your mod instance</dd><dt>setting</dt><dd>Type: <a href="T_MSCLoader_Settings">MSCLoader.Settings</a><br />Your settings variable</dd><dt>minValue</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">System.Int32</a><br />Min value of slider</dd><dt>maxValue</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">System.Int32</a><br />Max value of slider</dd><dt>textValues</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a>[]<br />Array of text values (array index equals to slider value)</dd></dl>

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="Overload_MSCLoader_Settings_AddSlider">AddSlider Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />