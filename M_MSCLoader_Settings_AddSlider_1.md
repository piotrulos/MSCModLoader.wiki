# Settings.AddSlider Method (String, String, Single, Single, Single, Action, Int32, Boolean)
 

Add Slider to settings menu

**Namespace:**&nbsp;<a href="N_MSCLoader">MSCLoader</a><br />**Assembly:**&nbsp;MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

## Syntax

**C#**<br />
``` C#
public static <a href="T_MSCLoader_SettingsSlider">SettingsSlider</a> AddSlider(
	string settingID,
	string name,
	float minValue,
	float maxValue,
	float value = 0f,
	Action onValueChanged = null,
	int decimalPoints = 2,
	bool visibleByDefault = true
)
```

<a href="https://github.com/piotrulos/MSCModLoader/tree/master/MSCLoader/MSCLoader/Settings.cs" title="View the source code">View Source</a><br />

#### Parameters
&nbsp;<dl><dt>settingID</dt><dd>Type: System.String<br />Unique settings ID for your mod</dd><dt>name</dt><dd>Type: System.String<br />Name of the setting</dd><dt>minValue</dt><dd>Type: System.Single<br />minimum float value</dd><dt>maxValue</dt><dd>Type: System.Single<br />maximum float value</dd><dt>value (Optional)</dt><dd>Type: System.Single<br />Default Value for this setting</dd><dt>onValueChanged (Optional)</dt><dd>Type: System.Action<br />Function to execute when slider value chang</dd><dt>decimalPoints (Optional)</dt><dd>Type: System.Int32<br />Round value to number of decimal points</dd><dt>visibleByDefault (Optional)</dt><dd>Type: System.Boolean<br />Visible by default (default=true)</dd></dl>

#### Return Value
Type: <a href="T_MSCLoader_SettingsSlider">SettingsSlider</a><br />SettingsSlider

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a><br /><a href="Overload_MSCLoader_Settings_AddSlider">AddSlider Overload</a><br /><a href="N_MSCLoader">MSCLoader Namespace</a><br />