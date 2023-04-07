# Settings.AddSlider Method (Mod, String, String, Int32, Int32, Int32, Action, String[])
 

Add Integer Slider to settings menu

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.2.11.286

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_SettingsSliderInt">SettingsSliderInt</a> AddSlider(
	<a href="T_MSCLoader_Mod">Mod</a> mod,
	string settingID,
	string name,
	int minValue,
	int maxValue,
	int value = 0,
	Action onValueChanged = null,
	string[] textValues = null
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>mod</dt><dd>Type: <a href="T_MSCLoader_Mod">MSCLoader.Mod</a><br />Your mod instance</dd><dt>settingID</dt><dd>Type: System.String<br />Unique settings ID for your mod</dd><dt>name</dt><dd>Type: System.String<br />Name of the setting</dd><dt>minValue</dt><dd>Type: System.Int32<br />minimum int value</dd><dt>maxValue</dt><dd>Type: System.Int32<br />maximum int value</dd><dt>value (Optional)</dt><dd>Type: System.Int32<br />Default Value for this setting</dd><dt>onValueChanged (Optional)</dt><dd>Type: System.Action<br />Function to execute when slider value change</dd><dt>textValues (Optional)</dt><dd>Type: System.String[]<br />Optional text values array (array index = slider value)</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_SettingsSliderInt">SettingsSliderInt</a><br />SettingsSliderInt

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="Overload_MSCLoader_Settings_AddSlider">AddSlider Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />