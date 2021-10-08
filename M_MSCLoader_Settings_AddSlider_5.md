# Settings.AddSlider Method (Mod, String, String, Single, Single, Single, Action, Int32)
 

Add Slider to settings menu

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_SettingsSlider">SettingsSlider</a> AddSlider(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> settingID,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> name,
	<a href="https://docs.microsoft.com/dotnet/api/system.single" target="_self">float</a> minValue,
	<a href="https://docs.microsoft.com/dotnet/api/system.single" target="_self">float</a> maxValue,
	<a href="https://docs.microsoft.com/dotnet/api/system.single" target="_self">float</a> value = 0f,
	<a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">Action</a> onValueChanged = null,
	<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">int</a> decimalPoints = 2
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Your mod instance</dd><dt>settingID</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Unique settings ID for your mod</dd><dt>name</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Name of the setting</dd><dt>minValue</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.single" target="_self">System.Single</a><br />minimum float value</dd><dt>maxValue</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.single" target="_self">System.Single</a><br />maximum float value</dd><dt>value (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.single" target="_self">System.Single</a><br />Default Value for this setting</dd><dt>onValueChanged (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">System.Action</a><br />Function to execute when slider value chang</dd><dt>decimalPoints (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">System.Int32</a><br />Round value to number of decimal points</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_SettingsSlider">SettingsSlider</a><br />\[Missing <returns> documentation for "M:MSCLoader.Settings.AddSlider(MSCLoader.Mod,System.String,System.String,System.Single,System.Single,System.Single,System.Action,System.Int32)"\]

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="Overload_MSCLoader_Settings_AddSlider">AddSlider Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />