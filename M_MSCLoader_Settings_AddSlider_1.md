# AddSlider(String, String, Single, Single, Single, Action, Int32, Boolean) Method


Add Slider to settings menu



## Definition
**Namespace:** <a href="N_MSCLoader">MSCLoader</a>  
**Assembly:** MSCLoader (in MSCLoader.dll) Version: 1.3.0.339

**C#**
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



<a href="https://github.com/piotrulos/MSCModLoader/blob/master/MSCLoader/MSCLoaderMSCLoader/Settings.cs" title="View the source code">

View Source</a>



#### Parameters
<dl><dt>  String</dt><dd>Unique settings ID for your mod</dd><dt>  String</dt><dd>Name of the setting</dd><dt>  Single</dt><dd>minimum float value</dd><dt>  Single</dt><dd>maximum float value</dd><dt>  Single  (Optional)</dt><dd>Default Value for this setting</dd><dt>  Action  (Optional)</dt><dd>Function to execute when slider value chang</dd><dt>  Int32  (Optional)</dt><dd>Round value to number of decimal points</dd><dt>  Boolean  (Optional)</dt><dd>Visible by default (default=true)</dd></dl>

#### Return Value
<a href="T_MSCLoader_SettingsSlider">SettingsSlider</a>  
SettingsSlider

## See Also


#### Reference
<a href="T_MSCLoader_Settings">Settings Class</a>  
<a href="Overload_MSCLoader_Settings_AddSlider">AddSlider Overload</a>  
<a href="N_MSCLoader">MSCLoader Namespace</a>  
