# Settings.AddSlider Method (Mod, String, String, Int32, Int32, Int32, Action, String[])
 

Add Integer Slider to settings menu

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.0.239

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_SettingsSliderInt">SettingsSliderInt</a> AddSlider(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> settingID,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a> name,
	<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">int</a> minValue,
	<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">int</a> maxValue,
	<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">int</a> value = 0,
	<a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">Action</a> onValueChanged = null,
	<a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">string</a>[] textValues = null
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Your mod instance</dd><dt>settingID</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Unique settings ID for your mod</dd><dt>name</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a><br />Name of the setting</dd><dt>minValue</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">System.Int32</a><br />minimum int value</dd><dt>maxValue</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">System.Int32</a><br />maximum int value</dd><dt>value (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_self">System.Int32</a><br />Default Value for this setting</dd><dt>onValueChanged (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.action" target="_self">System.Action</a><br />Function to execute when slider value change</dd><dt>textValues (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_self">System.String</a>[]<br />Optional text values array (array index = slider value)</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_SettingsSliderInt">SettingsSliderInt</a><br />SettingsSliderInt

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="Overload_MSCLoader_Settings_AddSlider">AddSlider Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />